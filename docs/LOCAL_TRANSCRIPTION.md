# Local (on-device) transcription

> **This doc describes the native macOS app** (`Wikily/`, the `native-rewrite`
> branch). It previously described a `whisper.cpp` sidecar bundled into the
> old Tauri app — that plan was scaffolded but never shipped. The native
> rewrite replaced it with Apple's own on-device Speech framework, which
> turned out to need none of the bundling/signing machinery this doc used to
> walk through. See `docs/NATIVE_REWRITE_ROADMAP.md` for where the rewrite
> stands overall.

Wikily is **local-first**: it transcribes call audio entirely on-device with
Apple's `SpeechAnalyzer` / `SpeechTranscriber` APIs (the `Speech` framework),
so no audio or transcript ever leaves the machine. There is no cloud fallback
and no "opt in to send audio to a server" path — Wikily doesn't have a cloud
speech provider at all. That's a real product decision, not a current
limitation: transcript content and wiki content can be sensitive, and the
whole design assumes it never has to leave the Mac.

## How it works

- `Wikily/Wikily/Transcription/SpeechAnalyzerTranscriber.swift` streams
  VAD-gated audio chunks into `SpeechAnalyzer`/`SpeechTranscriber` and gets
  back live, speaker-tagged transcript segments — no external process, no
  sidecar binary, no network call once the model is installed.
- The on-device model for a given language has to be downloaded once before
  it can be used — `Wikily/Wikily/Transcription/SpeechModelInstaller.swift`
  wraps Apple's `AssetInventory` API for this: it resolves the best matching
  locale for the user's system language, reports whether that locale's model
  is `.notInstalled` / `.downloading(fraction:)` / `.installed`, and drives
  the download with live progress. This is the **one moment in Wikily's
  lifetime that needs the network** — after it completes, transcription works
  fully offline.
- `SpeechModelState` (`Wikily/Wikily/Settings/SpeechModelState.swift`) is the
  shared observable both the first-run Setup Assistant and the **Model**
  settings tab bind to, so they can never disagree about what state the model
  is in. Both show the same "Download Speech Model" button and progress bar.

## What a user actually does

Nothing beyond clicking a button. There's no terminal, no script, no
config file:

1. First launch: the Setup Assistant checks the model state. If it's not
   installed, it shows a **Download Speech Model** button with a progress
   bar.
2. That download is Apple's own asset — a locale-specific speech model
   distributed and updated by the OS, not something Wikily builds, hosts, or
   bundles. Once it finishes, `SpeechModelInstaller.State` reports
   `.installed`.
3. From then on, every call is transcribed fully on-device. Nothing here
   needs re-running unless the user changes their system language to one that
   needs a different model, which the Model settings tab surfaces the same
   way.

If a locale has no on-device model at all, `SpeechModelInstaller.state`
reports `.unsupported` and the UI says so plainly rather than silently
falling back to something else — there's nothing to fall back *to*.

## Intel Macs

**Live transcription is not expected to work on Intel Macs.** Wikily hasn't
been tested on one; this is based on the sources below, checked in December
2026.

- Apple doesn't publish a list of supported Macs for `SpeechTranscriber`. It
  says to check [`isAvailable`][st-available], which depends on the device's
  hardware, and to disable the feature or use `DictationTranscriber` when it
  is false.
- The one direct test we found, on [an Intel machine running macOS
  26.7.1][intel-test], got `SpeechTranscriber.isAvailable == false` and no
  supported locales. The CPU it lists (Core i7-1265U) never shipped in a Mac,
  so it is probably not Apple hardware.
- Other developers, such as [Yap][yap], also treat this API as Apple
  silicon only.

**What an Intel user should see:** with no supported locales,
`SpeechModelInstaller.resolvedLocale()` returns `nil`, so starting a call fails
with "On-device transcription isn't available on this Mac." Nothing is sent to
a server.

**Who this affects:** Wikily requires macOS 26, which is also [the last macOS
release for Intel Macs][last-intel].

### Next step, if Intel support is wanted

Fall back to [`DictationTranscriber`][dt] when `SpeechTranscriber.isAvailable`
is false. Apple describes it as compatible with older devices, and it
transcribed a short clip correctly in the test above. It would keep
transcription on-device. Before shipping it, test on a real Intel Mac that
accuracy and speed hold up on a live, two-speaker call.

This replaces the older idea of cross-compiling `whisper.cpp` for x86_64,
which no longer applies because the app doesn't bundle `whisper.cpp`.

[st-available]: https://developer.apple.com/documentation/speech/speechtranscriber/isavailable
[dt]: https://developer.apple.com/documentation/speech/dictationtranscriber
[intel-test]: https://github.com/DisfiguredFanny/Updates/issues/1
[yap]: https://github.com/FrigadeHQ/yap
[last-intel]: https://www.macrumors.com/2026/04/18/macos-27-compatibility-change/

## Verifying end-to-end

Two headless diagnostics exercise this without opening the app:

```bash
# Install (or confirm) the on-device model for the current locale.
Wikily --install-speech-model

# Re-transcribe an existing WAV file or a directory of them, printing the
# windowed match decision and the standalone top-3 candidates per utterance —
# useful for isolating whether a bug is in transcription or in the wiki
# matcher.
Wikily --transcribe <path> --vault <wiki-path>
```

For the real capture path, `Wikily --probe-speech` builds the full audio
pipeline (device capture → VAD → `SpeechAnalyzer`) against a live microphone
and prints what comes back — see `Wikily/Wikily/Audio/CaptureDiagnostics.swift`
for what it and the sibling `--probe-audio`/`--capture-diagnostics` flags do.

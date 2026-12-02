# Silent Dictation macOS prototype

Captured: 2026-12-02
Repository: https://github.com/oliverbhull/silent-dictation

## Summary

Silent Dictation is a standalone macOS 14+ prototype. It recognizes a small, user-configurable set of phrases from AirPods motion data. It is not open-vocabulary speech-to-text. The repository README calls the supported terms a small vocabulary and starts with six phrases. [src-2026-12-02-005]

## How the prototype works

- Pair an ordinary spoken take with a silent mouthing of the same phrase. The app uses spoken audio for transcription and the spoken and silent examples for training. [src-2026-12-02-005]
- The current default phrases are “Go ahead,” “Stand by,” “Say again,” “All clear,” “Copy that,” and “On my way.” Each phrase starts with five spoken/silent pair slots. [src-2026-12-02-005]
- The Swift code reads six motion channels from Core Motion: three rotation-rate axes and three user-acceleration axes. [src-2026-12-02-005]
- The classifier resamples motion traces and compares them with labeled examples using banded dynamic time warping. It also records idle and head-movement controls to reject some non-phrase motion. This is a small template-matching classifier, not a general speech model. [src-2026-12-02-005]
- The app can score spoken-only and combined spoken-plus-silent models on the same evaluation round. The README says it reports phrase accuracy, rejected controls, and confusions. [src-2026-12-02-005]

## Runtime and setup

- The Swift package targets macOS 14 and has an executable target plus a test target. The build script runs a release Swift build, assembles a `.app` bundle, and signs it with the selected identity or an ad hoc signature. I read the script; I did not run it. [src-2026-12-02-005]
- The README asks users to wear and connect AirPods, select them as the sound output, and allow Motion & Fitness access if prompted. Spoken calibration takes also need microphone access. [src-2026-12-02-005]
- The app uses an installed Memo Agent Python runtime and local `whistle.cact` weights through the Cactus Whistle API to transcribe the spoken takes. The repository's `Resources/whistle.py` imports `cactus.Whistle`; it does not bundle that runtime or model. The adapter sets `CACTUS_TELEMETRY=0`. [src-2026-12-02-005]

## Local data

The repository code stores data under `~/Library/Application Support/Silent Dictation/`. It writes a dataset manifest, motion recordings, WAV recordings, and classifier models. The README says spoken WAV files are mono, 16-bit, and 16 kHz. The code creates its data, recording, and model directories with mode `0700`. These are local-code observations, not a full privacy or security audit. [src-2026-12-02-005]

## Repository and community snapshot

- GitHub showed one initial commit (`e31daa4`), one contributor, no tags, no published GitHub package, and 121 stars when inspected on 2026-12-02. These counts can change. [src-2026-12-02-005]
- The repository calls itself a prototype. No accuracy result is established by this capture. No tests, builds, or runtime behavior were reproduced. [src-2026-12-02-005]
- The one open issue reports a Swift build-system failure with “Unknown error parsing property list.” The reporter's Xcode version is not shown. The issue uses `./build.sh`, but the repository README shows `./scripts/build.sh`; I do not know if the first path is shorthand or the author's local setup. A commenter reports that `./scripts/build.sh` worked on Xcode 27. The issue remained marked `Backlog` when inspected. See [src-2026-12-02-006]. [src-2026-12-02-005]

## Evidence boundaries

The README describes a local workflow, but I did not audit all network or telemetry behavior. The code inspection confirms local file paths and an opt-out environment setting for the Cactus runtime; it does not prove that the full app or dependency stack makes no network requests. [src-2026-12-02-005]

The build-failure report and the Xcode 27 success reply describe different user environments. They do not establish a general build failure or a universal fix. [src-2026-12-02-006]

## Related capture

Hex is a separate local voice-dictation project for Mac, Windows, and Linux. It transcribes spoken input, while this prototype classifies a fixed phrase list from AirPods motion. See [src-2026-11-06-005]. [src-2026-12-02-005]

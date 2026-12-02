# NitroUI GitHub issue #972: Android text loses its final glyph

Captured: 2026-12-02
Issue: https://github.com/margelo/nitro-ui/issues/972

## Report

The reporter describes a one-line `Text` component that can receive a frame one pixel narrower than the measured width on a Pixel 7a at 420 dpi. At a 20 dp left edge, the reporter says headings such as `SOURCE` and `METHODS` lose their final glyph. The issue gives frame measurements, a reproduction, and a proposed rounding explanation. [src-2026-12-02-002]

The issue's environment section names NitroUI 0.2.0 and 0.2.1, Android 17, and a Pixel 7a release build. The reporter says the issue did not reproduce on a Pixel 9 Pro emulator or an iPhone 17e simulator running iOS 27.2. [src-2026-12-02-002]

## Status and evidence limits

GitHub marked the issue `Backlog` when inspected. The device results and cause analysis are the reporter's evidence. I did not reproduce the bug or verify a fix. Do not treat the issue as evidence that every Android device or NitroUI version has this behavior. [src-2026-12-02-002]

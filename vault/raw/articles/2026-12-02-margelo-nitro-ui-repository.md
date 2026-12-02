# margelo/nitro-ui GitHub repository snapshot

Captured: 2026-12-02
Repository: https://github.com/margelo/nitro-ui

## Summary

NitroUI is Margelo's React-and-TypeScript framework for building native iOS and Android apps. The repository says it renders UIKit and Android views on the main thread, bridges Swift and Kotlin through Nitro, and uses Lynx Starlight by default or Yoga for layout. These are project-documented claims, not results from a local build or test. [src-2026-12-02-001]

## Documented behavior

- React describes the UI. NitroUI maps it to UIKit and Android views. The docs say rendering is synchronous on the main thread. [src-2026-12-02-001]
- Native modules use TypeScript specifications and generated Nitro bindings to call Swift and Kotlin. [src-2026-12-02-001]
- Lynx Starlight is the default layout engine. The README says Yoga is also supported. [src-2026-12-02-001]
- The project says core packages are precompiled to Static Hermes Units/FFI. Its docs say the app keeps its `ios/` and `android/` directories in Git. [src-2026-12-02-001]
- The docs list View, Text, TextInput, Image, ScrollView, List, MaskedView, navigation, animations, gestures, safe areas, networking, and local storage. The listed pages describe intended APIs; this capture did not test them. [src-2026-12-02-001]
- The README provides a React Native and Expo migration skill. That is a migration aid, not evidence of drop-in compatibility. [src-2026-12-02-001]

## Setup requirements in the live installation guide

- Use Bun. The guide lists an Apple Silicon Mac for iOS or Android builds. It lists x86-64 Linux or Windows for Android builds. [src-2026-12-02-001]
- iOS needs Xcode 27 and an iOS Simulator runtime at iOS 16 or newer. [src-2026-12-02-001]
- Android needs JDK 17, Android SDK 36, NDK 29.0.14206865, CMake 3.22.1, Ninja, and Python 3. The device or emulator must use API 26 or newer. Set `ANDROID_HOME` and add `platform-tools` to `PATH`. [src-2026-12-02-001]
- The README quick start uses `bunx create-nitro-ui@latest MyApp`, then `bun run start`. The published npm metadata confirms `create-nitro-ui` and `nitro-ui-renderer` both have version 0.3.0 as latest at capture. [src-2026-12-02-001] [src-2026-12-02-004]

## Release and repository state

- GitHub lists v0.3.0 as the latest release, published on 2026-12-02. Its notes include Android builds on Windows x64, a split-view navigator, Android predictive-back support, and other fixes. [src-2026-12-02-001]
- The GitHub page says no GitHub Packages are published. The separate npm registry check shows the two packages above are published on npm. These are different registries, not conflicting package-status claims. [src-2026-12-02-001] [src-2026-12-02-004]
- The issue list showed 139 open issues and 131 pull requests at capture. These are point-in-time counts. They do not measure quality or readiness. [src-2026-12-02-001]
- Recent GitHub issue reports about text rendering and Dynamic Type are preserved separately. They are reports from issue authors, not independently reproduced here. See [src-2026-12-02-002] and [src-2026-12-02-003].

## Assessment boundary

Treat NitroUI as a separate React-based native-app framework, not as a standard React Native component library. Its docs and migration skill describe intended use, but this capture did not install, build, or test it. Verify the current API and issue status before choosing it for a production app. [src-2026-12-02-001]

## Related captures

- Margelo's separate `react-native-tgfx` project: [src-2026-11-04-011]
- `react-native-nitro-rolling-number`, a separate Nitro Modules library: [src-2026-11-06-016]

These related projects do not establish NitroUI compatibility or behavior. [src-2026-12-02-001]

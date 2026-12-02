# Whisker (whiskerrs/whisker) capture

## Source

- Repo: https://github.com/whiskerrs/whisker
- README: https://raw.githubusercontent.com/whiskerrs/whisker/main/README.md
- Docs site (linked by project): https://whisker.rs/docs
- CLI crate badge in README: whisker-cli on crates.io

## What it is

Whisker is a Rust framework for building native iOS, Android, desktop, and web apps. The README describes a fine-grained reactive runtime, Taffy layout, native Host renderers, typed styling via a `css!` macro, modules/routing, and hot reload across platforms, with no virtual DOM. Apps are written with `render!`/`#[component]` macros and signals/computed values.

## Developer workflow (project-described)

- Install CLI: `cargo install whisker-cli`; add Rust targets per platform (e.g., `aarch64-apple-ios-sim`, `aarch64-linux-android` + Android SDK/NDK/JDK, `wasm32-unknown-unknown`, `x86_64-apple-ios`).
- Scaffold and run: `whisker new my-app && cd my-app`; `whisker run ios|android|web|desktop`.
- `whisker run` watches source and hot-patches the running app in under a second without restart, preserving state for unedited components (project claim).
- App metadata/platform settings live in `whisker.rs`; `whisker run`/`whisker build` generate native projects under `gen/`.

## Status and license

- Status stated as pre-alpha: retained Rust runtime, typed styling, Host renderers, modules, routing, and hot reload work across iOS, Android, Web, and Desktop per README; APIs may change before 1.0.
- License: MIT OR Apache-2.0 at user's option.

## Caveats

All capability, platform, and hot-reload claims are from the project's README/docs links; not installed, built, run, or verified here. Pre-alpha status means API and platform behavior may change. The docs site and crate details were not fully audited in this capture.

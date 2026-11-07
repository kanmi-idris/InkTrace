# GPUI examples page capture

## User-supplied link

- https://gpui.rs/examples/#accessibility-and-testing

## What the page says

The official GPUI examples page describes GPUI as a Rust UI framework that draws its own interface with the GPU, rather than embedding a browser or using platform-native widgets. It uses Metal on macOS, DirectX 11 on Windows, and wgpu on Linux, with X11 or Wayland handling Linux windowing.

- Views and state: an app opens a window with a root view. A view is a Rust struct implementing Render; its render method builds a tree of elements. Handlers mutate state and call cx.notify() to request a rerender; a field change alone does nothing.
- Layout and styling: the styling API resembles Tailwind utility methods written as Rust calls (flex, grid, gap). The page says there is not total CSS compatibility; GPUI implements features needed to build Zed and Delta, plus community-driven ones. A grid layout example switches between a five-column grid and a stacked flex layout through container_query.
- Events and application logic: mouse handlers run Rust directly; keyboard shortcuts use GPUI actions with a key context. There is no browser-to-Rust RPC boundary. Slow work like disk or network I/O stays off the UI thread. Headless app tests are linked from this section, not a separate anchor section (see the mismatch note below).
- Accessibility: the page says the developer is responsible for making custom controls accessible, similar to the web. GPUI uses AccessKit to expose an accessibility tree. The linked guide lives inside the Zed repository at crates/gpui/src/_accessibility.rs.
- Try it out: GPUI provides the UI framework, not app architecture. It does not provide a browser DOM and does not turn its controls into native platform widgets automatically.

## Anchor mismatch at capture

The page's "On this page" nav advertises five anchors: #start-here, #layout-and-styling, #desktop-app-patterns, #accessibility-and-testing, and #more-examples. In the rendered page only #layout-and-styling resolves to an element; the other four have no matching element in the DOM at capture. The clicked anchor #accessibility-and-testing therefore lands on the top of the page rather than a section. The accessibility and testing material is instead spread across the page's "Accessibility" heading and the "counter and testing example" link inside "Views and state".

## What the linked testing example covers

The linked example, crates/gpui/examples/testing.rs in the Zed repository, demonstrates the GPUI testing infrastructure in the same file as a working counter app:

- The #[gpui::test] macro injects a TestAppContext.
- Basic state updates are tested directly; synchronous side effects run after an update completes.
- Window-dependent behavior uses VisualTestContext.from_window, and action dispatch through a FocusHandle works against the element tree.
- The async executor is single-threaded: detached background tasks run only after cx.run_until_parked(), and awaiting on external systems panics unless allow_parking() is enabled.
- Property testing is supported via an iterations flag with an injected StdRng.
- Two TestAppContext parameters model distributed peers. The example includes a mocking pattern with a shared mock network, and run_until_parked randomly interleaves apps sharing a dispatcher to exercise order robustness.

These are the example's own documented testing patterns. I did not run or build GPUI.

## No GPUI install or run

The user pattern requires no installation. Nothing was installed, built, or executed for this capture.

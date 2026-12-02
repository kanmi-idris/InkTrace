# AnimateReactNative.com refresh / agent features capture

## Sources

- Site: https://animatereactnative.com/
- User-shared post context (2026-11-07, Catalin Miron @mironcatalin): "Fresh look and new functionality for https://AnimateReactNative.com - mcp - a new reanimated animation skill ⭐️ - open source cli - every animation has its own prompt" (thread, link via t.co; t.co target not resolved in this capture beyond the post text).
- Open-source items linked from site: skill `npx skills add animate-react-native/skill` / https://github.com/animate-react-native/skill; libraries under https://github.com/orgs/animate-react-native/repositories (marquee, stagger, accordion, ggwave, skia-loaders); CLI referenced as `npx @animatereactnative/cli ...`.

## What it is (site-described)

AnimateReactNative.com is a library of React Native animations "built by hand with Reanimated, Moti and Skia" (153 animations stated on page). The refreshed offering emphasizes agent-friendly access: copy source, add via CLI command, or let a coding agent pull animations in via MCP and adapt them.

## Announced/refreshed features visible on site

- **MCP server**: HTTP endpoint `https://www.animatereactnative.com/mcp` (example: `claude mcp add --transport http animatereactnative https://www.animatereactnative.com/mcp`). Tools described: `search_animations`, `get_animation`, `list_collections`, `get_motion_guide`. Site states first-time GitHub sign-in; searching free with any account, source of paid animations requires a license.
- **Animation skill**: free skill `npx skills add animate-react-native/skill` for Claude Code/Cursor/Codex with motion patterns "distilled from the catalog and checked against Reanimated 4"; five reference areas mentioned (core concepts, gestures, scroll and lists, animation math, performance). No license required per site.
- **CLI / local sync**: `npx @animatereactnative/cli add <animation>` and `npx @animatereactnative/cli sync` shown; sync copies library into a local folder (example `~/.animatereactnative`) with registry, per-animation source/meta/prompt, and skill. Site calls the CLI an open-source entry point in the user post; CLI package name is shown on site.
- **Per-animation prompt**: each animation presented as having a prompt (written from source) to paste into an agent, naming files/packages/motion to keep and allowing customization; can fall back to CLI if MCP not set up.
- **Other site claims**: preview app to run animations on device, 11 shared element transitions, compatibility stated as Expo SDK 54+ (57/58 included), React Native 0.81+, Reanimated 3/4, Gesture Handler 2, Skia 2, New Architecture supported. Pricing shown as Free ($0, limited), Pro one-time $79.99 (~~$199~~) for full library/lifetime updates/unlimited projects, and Team tier.

## Caveats

All claims, counts (153 animations, developer count), compatibility statements, pricing, and licensing/feature descriptions are from the site and user-shared post as captured; not independently verified, purchased, installed, or tested here. MCP/CLI/skill behavior, license enforcement, and animation quality were not evaluated. The t.co link in the post was not resolved to a separate article in this capture.

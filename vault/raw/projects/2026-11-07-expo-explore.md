# Expo Explore capture

## Sources

- Repo: https://github.com/expo/explore
- README (raw): https://raw.githubusercontent.com/expo/explore/main/README.md
- User-shared post context (2026-11-07): "one of the first things people want to build when they have access to agents + cloud simulators is a tool to map out their app states. here's an experiment that @DaehyeonMun and i collaborated on: expo explore..." with inspiration credit to @aleqsio for screenmap and revyl atlas.

## What it is (project-described)

Expo Explore maps an app as screenshots of screens connected by the taps between them. For pull requests it can capture screens a PR changes, before and after, on Expo Simulators and post a visual review; on macOS it can also run on a local simulator. It can also explore a simulator build of an app to map reached screens.

## Key capabilities (from README)

- Visual review artifacts: compare changed screens before/after with changed regions outlined; screens/grid or filmstrip views; PR comments with report links and added/removed/modified screens (with CI setup). Example report linked by project: euxy (explore-example).
- Two main workflows: review a change in an Expo app (`capture`) and explore a binary/build (`explore:binary`, `.app/.tar.gz/simulator .ipa/.apk`) or an existing simulator session (`explore:session`).
- Agent-assisted exploration: can tap through an app using Claude Code/Codex login or API keys (Anthropic/OpenAI); replay mode (`--replay steps.json`) can run fixed steps without a model. Options include hints, destructive-action blocking by default, max duration/screens/actions limits.
- Capture modes for reviews: deterministic (deep-link/open routes with config) and agent (model navigates); CI workflows generated via `npx @expo/explore setup`.
- Targets local simulators (`--simulator local`, Xcode/Android SDK as applicable) or Expo Simulators (preview/waitlist mentioned). Device controllers include agent-device (default) and Argent. Multi-platform/target configs supported.
- Local artifacts: runs kept on machine (30 days per README), cache in `~/.cache/expo-explore`, `reports` command to list/reopen/host; hosted previews possible with Expo Hosting/EAS project (`hosting: eas`, EXPO_TOKEN considerations).

## Requirements/constraints (project-documented)

- Review a change: Expo SDK 57+ with Expo Router 57+ or React Navigation 6+, Expo account, EAS build profiles (`ios.simulator: true` for iOS, `android.buildType: apk` for Android, not a dev build), Expo Services environment without secret-visibility/file variables. Node.js 24.12+.
- Explore a build: simulator build of an app and Claude Code/Codex login or API key; local simulator path can avoid Expo account for that flow per README.
- CI needs admin access to GitHub repo and secrets as listed by `doctor` (e.g. EXPO_TOKEN, app-test secrets for `{{secret:NAME}}`).
- README warns: a review runs both commits' code on your machine (installs deps, evaluates config, bundles JS); review only commits you would run yourself.

## License

MIT (LICENSE linked in README/repo).

## Caveats

All behavior, performance, compatibility, and safety claims are from the README/user-shared context and were not installed, run, or verified here. Expo Simulators is described as preview (waitlist). Agent-driven runs may incur model and Expo Services usage; CI and hosted-preview setup involve tokens/projects and should be reviewed before use. The collaboration/inspiration attribution above is from the user-shared post and was not independently verified beyond that message.

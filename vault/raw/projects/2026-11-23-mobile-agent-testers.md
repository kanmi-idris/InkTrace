# mobile-agent-testers capture

## Sources

- Repository: https://github.com/pierridotite/mobile-agent-testers
- README: https://raw.githubusercontent.com/pierridotite/mobile-agent-testers/main/README.md
- Privacy: https://raw.githubusercontent.com/pierridotite/mobile-agent-testers/main/PRIVACY.md
- Agent brief: https://raw.githubusercontent.com/pierridotite/mobile-agent-testers/main/AGENT_BRIEF.md
- Compare: https://raw.githubusercontent.com/pierridotite/mobile-agent-testers/main/docs/compare.md
- Cheaper models: https://raw.githubusercontent.com/pierridotite/mobile-agent-testers/main/docs/cheaper-models.md
- Applied examples: https://raw.githubusercontent.com/pierridotite/mobile-agent-testers/main/docs/examples.md
- LocalSend run: https://raw.githubusercontent.com/pierridotite/mobile-agent-testers/main/docs/runs/localsend-20.md
- Workflow: https://raw.githubusercontent.com/pierridotite/mobile-agent-testers/main/.github/workflows/agent-testers.yml
- Personas: https://raw.githubusercontent.com/pierridotite/mobile-agent-testers/main/personas.json
- License: MIT
- Captured 2026-11-23 via GitHub README/browser snapshot plus primary repo docs/workflow.

## What it does (project-described)

mobile-agent-testers is an open-source exploratory mobile QA workflow. It builds (or uses prebuilt builds of) an app, then gives each persona a separate Android emulator or iOS Simulator and a Claude Code agent. Agents navigate the app by reading screenshots/accessibility information and using tap, gesture, and typing tools. They test a persona goal and write findings with numbered screenshots. The project aims to find unanticipated broken flows, layout/accessibility issues, translation gaps, confusing copy, and state/relaunch problems without writing test scripts.

The workflow supports Flutter, React Native/Expo, native Android/iOS, Kotlin Multiplatform, Capacitor/Ionic, and .NET MAUI beta, with custom build commands for other apps. It runs through GitHub Actions (Linux for Android, macOS for iOS); it does not require a Mac on the user's side.

## Modes and inputs

- Explore as a new user (default), focus on one feature via a brief, reproduce an issue on each device, generate an improvement report, or compare two branches/builds with the same personas.
- 20 supplied personas: a mix of iOS/Android, 14 stated languages, RTL Arabic, tablets, dark/light themes, small to largest accessibility text, different task goals/user profiles.
- Inputs include source repo/ref, app directory/ID, personas per platform, brief, bug report, model/base URL, framework, custom build/app paths, build args, blocked analytics hosts, and optional encrypted screen recording.
- Default is Claude Sonnet; docs offer Haiku or Anthropic-compatible model endpoints. Screenshot/image understanding and reasoning quality are material dependencies; model variants can be blind or less reliable.
- Each persona is instructed to take/read a screenshot after every action, never clear app data or reinstall, use test email addresses, stop around 30 actions, and report issue reproduction steps, expected/actual result, severity, screenshots, and persona opinion.
- Accessibility checks inspect unnamed controls and touch targets under 48 dp / 44 pt, then ask the agent to verify them in screenshots.

## Cost and concurrency (project-documented)

- README states GitHub runners are free for public repositories and model usage in its sample runs was $0.15-$0.55 per agent. A 20-phone LocalSend run is reported at 69 minutes total and $4.62 model usage; 10 Android AnkiDroid agents reportedly took under 10 minutes and $4.69.
- The workflow config caps Android matrix parallelism at 10 and iOS at 5; README notes the free plan runs five macOS jobs at once. Therefore the project can run a 20-persona batch but not all 20 jobs necessarily start simultaneously.
- Private repository use consumes the user's Actions minutes; README notes macOS minutes count ten times on the cited plan.
- Cost claims depend on model/provider, screenshots, run duration, cache/pricing, and GitHub plan. They are author-reported examples, not general estimates.

## Reported examples (author-reported)

- LocalSend: 20 devices (10 Android + 10 iOS), 14 languages, 103 reports grouped manually to 46 distinct bugs, including one blocker (message dialog overflowing on an iPhone SE in Swedish at largest accessibility text); $4.62 model usage, 69 minutes.
- AnkiDroid: 10 Android emulators, 83 reports grouped to 43 distinct issues, including buttons cut at 200% text and untranslated welcome-screen button; $4.69, under 10 minutes.
- Flutter animation sample: two agents independently found the same typo; Android agent also reported dark mode issue; $0.47.
- Demo app: 4 personas reportedly found 9 of 11 planted bugs plus unplanted issues in one run, $0.87 model usage.
- Project warns the model sometimes mistakes simulator UI (three LocalSend agents reported the English keyboard as app UI), paths vary between runs, and short agent sessions do not cover every corner. Findings need screenshot review; the README says reports are not deterministic regression tests.

## Privacy and data flow (primary docs/workflow)

- Project states it has no server, analytics, or account. Workflow runs in the user's own GitHub repository and calls Claude API with the user's credentials (or an Anthropic-compatible endpoint/key). The app is built and exercised on GitHub-hosted runners.
- Repo is public-template-capable; GitHub Actions logs are public for public repositories. The project encrypts app build artifacts, reports, screenshots, videos, and build logs before artifact upload. Setup creates an RSA-4096 key pair: public key `results_public.pem` is committed; private key stays on the user's machine under `~/.mobile-agent-testers/`. Local `collect.sh` decrypts uploaded artifacts.
- Workflow source shows reports encrypted with a fresh passphrase and key-wrapped using the public key; encrypted report artifacts have 14-day retention, encrypted build artifacts 3 days, build-log artifacts 7 days. Raw public Actions logs may still reveal any data a workflow step prints, so avoid secrets in public run inputs/output.
- App screens are supplied to Claude/model during navigation. On the user's computer, `collect.sh` sends report titles, screens, and severities to Claude through the user's Claude Code login to group duplicates; `SUMMARY_GROUPING=0` skips that step.
- Test accounts only; the README explicitly says never use real accounts. For private app source, a read-only `SOURCE_REPO_TOKEN` can be used, or prebuilt artifacts can be supplied. Put secret build arguments in the `BUILD_ARGS` secret because workflow inputs are public on public repos.
- README says analytics hosts listed in `block_hosts` are blocked inside test phones. Network blocking is configurable and does not equal a complete network sandbox.

## Limits and intended use

This is stochastic exploratory testing: two runs do not take identical paths. Use deterministic scripted tests (Maestro/Appium/Detox/etc.) for stable regression coverage; use these agents as a pre-release exploratory layer and inspect screenshots before filing findings. Human beta testers still answer whether the product is worthwhile.

## Caveats and scope

All capabilities, benchmark examples, price figures, and privacy/security descriptions are project-stated. I read docs and workflow but did not install, fork, configure secrets, build an app, launch a simulator, or execute a run. The encryption scheme and threat model were not independently audited. The README says GitHub logs are public while sensitive reports/artifacts are encrypted; avoid treating this as a sandbox for production data or credentials.

## Relation to Expo Explore

The adjacent Expo Explore capture [src-2026-11-07-005] describes screen/state mapping and before/after visual review for app builds and pull requests. This project instead emphasizes persona-driven exploratory testing: agents try tasks on varied device/language/accessibility configurations and report issues with screenshots. The tools are complementary; neither project's claimed behavior was independently tested here.

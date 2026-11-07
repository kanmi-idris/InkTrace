# Promptfoo intro docs capture

## Sources

- User link: https://www.promptfoo.dev/docs/intro/
- Repository: https://github.com/promptfoo/promptfoo
- npm registry: https://registry.npmjs.org/promptfoo
- Acquisition note: https://www.promptfoo.dev/blog/promptfoo-joining-openai/

## What the intro page says

Promptfoo describes itself as an open-source CLI and library for evaluating and red-teaming LLM apps, aiming at test-driven LLM development rather than trial-and-error. Documented capabilities: use-case-specific benchmarks for prompts, models, and RAGs; automated red teaming and pentesting for security; speed via caching, concurrency, and live reloading; automatic scoring through defined metrics; and use as a CLI, library, or in CI/CD. Provider support covers OpenAI, Anthropic, Azure, Google, HuggingFace, open-source models such as Llama, and custom API providers.

The page's workflow: define test cases, configure the evaluation (prompts, test cases, providers), run it via CLI or library, analyze results in a structured view or web UI, and keep expanding test cases in a feedback loop.

Claims attributed to the project: originally built for LLM apps serving over 10 million users in production; declarative test cases without code or notebooks; language-agnostic (Python, JavaScript, or others); built-in sharing with a web viewer; and privacy through running evaluations fully locally, talking directly with the LLM. The "battle-tested" and "private" statements are the project's own claims.

## Repository and package facts at capture

GitHub API (Nov 6, 2026): TypeScript; 26,908 stars; 2,668 forks; 921 open issues; created 2023-04-28; last push 2026-11-06; MIT license; default branch main. The repo README says Promptfoo is "now part of OpenAI" while remaining open source and MIT licensed.

npm registry: latest version 0.125.1, published 2026-10-25; package first posted 2023-05-03; 427 published versions; license MIT; engines Node.js >= 22.22.0; binaries `pf` and `promptfoo`. Install paths named by the README: npm install -g promptfoo, brew install promptfoo, pip install promptfoo, or npx promptfoo@latest. Providers generally need API keys in the environment.

## Acquisition note

The company's own blog post announces that Promptfoo "agreed to be acquired by OpenAI," that it will remain open source, and that closing conditions still apply at the time of writing. Founders Ian Webster and Michael D'Angelo report 350k+ cumulative developers, 130k active each month, and reliance by teams at more than 25 percent of the Fortune 500. The post says Promptfoo was founded in 2024, while the npm package and GitHub repository date from spring 2023. No independent source verifies the acquisition beyond the company's own announcement.

## No install or run

Per the user's standing pattern for this vault, nothing was installed, executed, benchmarked, or licensed for use. The package was never downloaded beyond the registry metadata.

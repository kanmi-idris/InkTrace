# TokenEconomizer capture

## Sources

- User-shared links: https://github.com/microsoft/TokenEco (truncated/404 as given) and https://huggingface.co/papers/2610.22732
- Resolved repo: https://github.com/microsoft/TokenEconomizer (Apache-2.0)
- Project page: https://tokeneconomizer.github.io/
- Paper: arXiv:2610.22732, "TokenEconomizer: Experience-Driven Black-Box Cost Control for Coding Agents" (submitted 2026-10-15, cs.CL)
- Authors: Aaron J. Li (UC Berkeley), Weijia Xu, Chandan Singh, Zixiao Chen, Jeevana Priya Inala, Charlotte Siska, Acar Tamersoy, Bin Yu, Ion Stoica, Michel Galley, Jianfeng Gao (Microsoft Research / Microsoft Security)

## What it is

TokenEconomizer is a black-box external controller for coding agents. It learns per-repository from completed sessions and applies three mechanisms to later sessions without changing the agent's model, weights, or loop: (1) micro-skills - inject short, evidence-gated repository facts at session start (proposed from repeated failures and periodic LLM review, confirmed across sessions, dropped on contradiction); (2) tool pruning - stop loading tools that remain unused across prompts/sessions through the agent's own settings; (3) failure-loop intervention - a judge checks turns showing repeated failures/error churn and can redirect once (configurable) or tell the user how to stop; it never stops a turn itself. Learned state stays local in `~/.tokeneconomizer`. The plugin's own model calls run through the user's agent/login and are included in reported costs.

## Supported agents (from README/project page)

Claude Code, Codex, GitHub Copilot CLI, and Pi are the main targets; opencode, Cursor Agent, Grok Build, Hermes Agent, and Antigravity CLI have experimental support with narrower behavior (e.g., tool pruning not available on several experimental hosts; Antigravity runs micro-skills LLM-free facts only). Requires Python 3.10+ on PATH. Install is clone-plus-plugin install per agent.

## Reported results (author-reported)

- SWE-Bench: 18.4-30.9% lower mean token cost across five agent-model combinations, cheaper in all 30 repository x combination cells; Pass@1 up in 4 of 5 combinations. Costs include controller model calls.
- Web-Bench: 16-21% lower.
- Security-auditing benchmarks (new repository per task, so micro-skills off): 6-20% lower, depending on task structure.
- Fixed strategies compared (RTK, Serena, RepoMap) were not cheaper everywhere across repositories in the paper's 60-task profile; TokenEconomizer's claim is adaptive per-repository learning.

## Caveats

All benchmark numbers, Pass@1 comparisons, and savings claims are author-reported from the paper/project page; not reproduced here. "Comparable task success" and Pass@1 gains depend on the evaluated tasks, agent versions, models, repository order, and settings (micro-skills off by default). Tool-pruning behavior differs by host agent and may rewrite local agent settings files (with safeguards described in the README). I did not clone, install, run, or benchmark TokenEconomizer, and I did not verify the arXiv PDF contents beyond the abstract/metadata pages.

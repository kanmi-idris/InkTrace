# QuiverAI site and model capture

## Sources

- User link: https://quiver.ai/
- Model update post: https://quiver.ai/blog/introducing-arrow-2-0
- Developer docs: https://docs.quiver.ai/developers
- npm CLI registry record: https://registry.npmjs.org/quiverai

## What the site says

QuiverAI markets itself as frontier AI for design: foundational models for generating, editing, and animating vector graphics, built by researchers for designers. Public use cases:

- Logos: production-ready SVG logos from text or references.
- Typography: custom vector letterforms and fonts, explicitly "coming soon."
- Illustrations: fully vector, editable and recolorable.
- Animations: animates existing SVGs directly, keeping them lightweight and controllable.

The stated philosophy in the Arrow 2 update is that vectors should be intentionally crafted through code. The update presents two models:

- Arrow 2: faster generation, cleaner geometry with fewer and more precise control points, and stronger composition respecting spacing, padding, and alignment. Use when speed and cost per asset are the priority.
- Arrow 2 Telos: pairs Arrow speed with frontier-model refinement for harder creative briefs.

Animation works on shapes and groups already present inside an SVG, which the post says suits interface motion and flat, structured artwork. Vectorization converts raster images into editable SVGs. All quality, speed, and "cleaner geometry" statements are company-reported; this capture did not generate any SVG or verify outputs.

## Developer surface at capture

Documented operational details:

- Sandbox keys: `sk_test_` keys return deterministic output with no model dispatch and nothing billed.
- Rate limiting: X-RateLimit-Limit, -Remaining, and -Reset headers on every response; Retry-After on 429.
- Request IDs: X-Request-ID on every response, plus an echoed X-Trace-ID.
- Agents: a hosted MCP server for agent workflows, plus plugins for Cursor and Codex.
- CLI: `npx quiverai add <creation>` installs SVGs as React components.
- SDKs: @quiverai/sdk for Node.js and @ai-sdk/open-responses for the Vercel AI SDK.

The blog timeline shows QuiverAI MCP (Jun 9, 2026), a Timbal AI integration (May 19, 2026), and Arrow 2 with Arrow 2 Telos (Sep 7, 2026).

## npm CLI package facts

Registry: quiverai latest 1.0.3, published 2026-10-30; 11 versions since 2026-06-23; binary `quiverai`; description "QuiverAI CLI: add creations to React projects"; license field is "UNLICENSED". The package's repository link points at github.com/quiverai/quiverai-monorepo, which returned HTTP 404 from the GitHub API at capture, so the linked source is private or removed. The npm "UNLICENSED" field means the author has not granted a public license; confirm terms separately before reuse.

## Scope

This is a hosted, commercial model service. I did not create an account, call the API, generate an SVG, or install the CLI or SDK. Model outputs and every benchmark-free quality claim remain vendor-reported.

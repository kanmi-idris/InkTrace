# Pixel Point compress-video skill post

## Sources

- User-pasted post text
- Skill repository: https://github.com/pixel-point/skills
- Skill file: https://github.com/pixel-point/skills/blob/main/skills/compress-video/SKILL.md
- Prior related vault capture: Aval interactive video format by Pixel Point [src-2026-07-16-002]

## The post's text, as provided

> Save this skill and let your AI run it overnight to optimize all the videos on your website, in your product, or in your mobile app. All locally, completely free.
>
> Reduce video file sizes by up to 80-90% in some cases without any noticeable loss in visual quality.
>
> A few years ago, I wrote an article explaining exactly how I optimize videos for the web using FFmpeg. Now anyone can optimize videos the same way I do, using just this single skill. No technical knowledge required.
>
> How to install: npx skills add pixel-point/skills --skill compress-video
>
> /compress-video <file-path>
> /compress-video audit <folder-path> / <url>
> /compress-video compare quality of <file-path>
> /compress-video scan and optimize this project

## Claim discipline

- "Completely free, all local": accurate as a description of the tool (FFmpeg on the user's machine, MIT-licensed installer), though running it still consumes compute time. The vendor neither charges nor phones home per the skill text, but that is an instruction-sheet reading, not an audit.
- "80-90% smaller": a marketing claim. The skill itself promises no numbers; outcomes depend on the source bitrate, codec, and CRF. Served-video savings claims are not verified by this capture.
- "No technical knowledge required": the four installed workflows do hide FFmpeg invocation behind agent commands; the compare workflow outputs tables meant for a human decision.
- "Mobile app": the skill text mentions web projects; nothing mobile-specific in the instructions. Treat the user post's mobile claim as unverified.

## What the skill actually instructs

- Two workflows touch only the local machine: one-file compression and quality comparison. Two website workflows (audit, scan-and-optimize) require browser tools plus repository access.
- File compression defaults: produce two outputs per input from one invocation - VP9/WebM at CRF 42, H.265/MP4 at CRF 30 (AV1 at CRF 42 only on request), 8-bit yuv420p, odd dimensions normalized, frame rate capped at 30 fps only above 30 fps with an explicit user decision, and audio dropped automatically when the peak analysis shows <= -50 dBFS for every stream. It also produces an HTML <video> snippet, adding AV1 only when created, with a built codec string.
- Verification rules: every encode is checked by codec, dimensions, duration, frame rate, pixel format, audio, and decode success; the report lists exact commands.
- The audit workflow reports video-by-video candidates without changing files. The scan-and-optimize workflow can edit project source: replacing assets, updating references, and verifying playback. Its instructions include retaining fullscreen/larger sources, preserving captions/posters/controls, and distinguishing storage savings from transfer savings.
- The installer is the Vercel skills CLI (`npx skills add`), fetched from GitHub with no build step. Requires Node.js 22.20+ and Git.

## Safety and autonomy notes

The full scan-and-optimize workflow is instructable end-to-end. An unattended overnight run would edit repo source files and swap media assets before a human review. Git isolation is required for the user's stated scenario, plus an explicit narrower scope if only part of the project is intended. The skill's own text asks before frame-rate caps, not before mass file replacement.

Not an Aside skill: this targets coding agents such as Claude Code, Codex, or Cursor. Side-loading into this vault via an npx installer would modify a project's agent configuration, and no agent tool runs here. This is a documented reference, not an installed skill in this project.

## Coverage relationship

Same maker as the Aval interactive video format captured earlier in this vault [src-2026-07-16-002].

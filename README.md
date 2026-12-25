# Saman's Skills

[![skills.sh](https://skills.sh/b/samanhappy/skills)](https://skills.sh/samanhappy/skills)

Personal agent skills I use to build real software with discipline, feedback loops, and a healthy respect for tests.

I’m [Saman](https://github.com/samanhappy) — a software engineer based in Nanjing, China, with 15+ years of experience building backend systems, AI infrastructure, and developer tools. I build in public at [samanhappy.com](https://samanhappy.com/) and care a lot about craftsmanship over cargo-cult speed.

This repository is where I collect the skills I actually want my coding agents to use. They are designed to work across projects and follow each project's local conventions.

Current skills:

- **[my-open-work](./skills/engineering/my-open-work/SKILL.md)** — Reconcile open work across projects and agents, recover failures, verify deliveries, and surface human decisions.
- **[ship](./skills/engineering/ship/SKILL.md)** — Triage one GitHub issue or problem, ship a confirmed fix, and follow its PR through CI and review.
- **[continuous-review](./skills/engineering/continuous-review/SKILL.md)** — Review one GitHub PR comprehensively, then review new changes as commits arrive.
- **[repository-review](./skills/engineering/repository-review/SKILL.md)** — Assign one subagent per unreviewed `agent:pending` PR in a fixed batch and follow each through `owner:review`.
- **[verified-dev](./skills/engineering/verified-dev/SKILL.md)** — Disciplined, verification-driven development with a Red → Green → Refactor loop and visual proof.
- **[invariant-registry](./skills/engineering/invariant-registry/SKILL.md)** — Discover, define, review, and maintain project invariants with evidence and human approval, on explicit invocation.
- **[learn-through-coding](./skills/engineering/learn-through-coding/SKILL.md)** — Build engineering judgment through scaffolded questions, predictions, and verification while implementing, debugging, or analyzing code.
- **[human-understanding](./skills/engineering/human-understanding/SKILL.md)** — Identify, assess, and consolidate durable human understanding in AI-assisted engineering.
- **[optimize-prompt](./skills/engineering/optimize-prompt/SKILL.md)** — Diagnose and optimize agent prompts via decision-chain analysis and invariant fixes.
- **[explain-diff-html](./skills/engineering/explain-diff-html/SKILL.md)** — Create an interactive HTML walkthrough of a code change with diagrams and a quiz. [Source: Geoffrey Litt](https://gist.github.com/geoffreylitt/a29df1b5f9865506e8952488eac3d524).
- **[clip-subtitle-video](./skills/media/clip-subtitle-video/SKILL.md)** — Clip videos and burn bilingual subtitles into MP4 deliverables.
- **[editorial-cover](./skills/media/editorial-cover/SKILL.md)** — Create concept-first editorial covers for technical writing in a consistent visual style.
- **[clean-paper-scan](./skills/documents/clean-paper-scan/SKILL.md)** — Turn phone photos of paper documents into clean printable A4 PDFs: erase handwriting, remove shadows and show-through, straighten curled pages, clear edge grime.
- **[write-blog](./skills/writing/write-blog/SKILL.md)** — Write deep-analysis technical blog posts in Chinese.
- **[review-blog](./skills/writing/review-blog/SKILL.md)** — Review and refine technical blog posts and bilingual editions for accuracy, capability boundaries, narrative flow, and visual alignment.
- **[translate-blog](./skills/writing/translate-blog/SKILL.md)** — Translate English technical blog posts to Chinese with glossary-driven terminology consistency.

## Quickstart

1. Install from `skills.sh`:

```bash
npx skills@latest add samanhappy/skills
```

2. Choose the skills you want to install.

3. Start with [`/verified-dev`](./skills/engineering/verified-dev/SKILL.md) when you want a change driven by tests first.

## Why this repo exists

AI can write code quickly. That does **not** automatically mean it writes good code.

I use skills like these to push agents toward better engineering habits:

- clarify the behavior before changing code
- prefer feedback loops over guesswork
- write the smallest change that proves value
- keep quality high while still shipping fast

That philosophy matches how I work elsewhere too:

- building [MCPHub](https://github.com/samanhappy/mcphub), a popular open-source MCP orchestration platform
- practicing AI Coding + TDD daily
- writing about engineering decisions and AI-native workflows at [samanhappy.com](https://samanhappy.com/)

## Reference

### Engineering

- **[my-open-work](./skills/engineering/my-open-work/SKILL.md)** — Reconcile open work across projects and agents, recover failures, verify deliveries, and surface human decisions.
- **[ship](./skills/engineering/ship/SKILL.md)** — Triage one GitHub issue or problem, ship a confirmed fix, and follow its PR through CI and review.
- **[continuous-review](./skills/engineering/continuous-review/SKILL.md)** — Review one GitHub PR comprehensively, then review new changes as commits arrive.
- **[repository-review](./skills/engineering/repository-review/SKILL.md)** — Assign one subagent per unreviewed `agent:pending` PR in a fixed batch and follow each through `owner:review`.
- **[verified-dev](./skills/engineering/verified-dev/SKILL.md)** — Disciplined, verification-driven development with a red-green-refactor loop and visual proof.
- **[invariant-registry](./skills/engineering/invariant-registry/SKILL.md)** — Explicitly manage evidence-backed project invariants, with risk-ranked review batches and human approval.
- **[learn-through-coding](./skills/engineering/learn-through-coding/SKILL.md)** — Build engineering judgment through scaffolded questions, predictions, and verification while implementing, debugging, or analyzing code.
- **[human-understanding](./skills/engineering/human-understanding/SKILL.md)** — Identify, assess, and consolidate durable human understanding in AI-assisted engineering.
- **[optimize-prompt](./skills/engineering/optimize-prompt/SKILL.md)** — Diagnose and optimize agent prompts via decision-chain analysis and invariant fixes.
- **[explain-diff-html](./skills/engineering/explain-diff-html/SKILL.md)** — Create an interactive HTML walkthrough of a code change with diagrams and a quiz. [Source: Geoffrey Litt](https://gist.github.com/geoffreylitt/a29df1b5f9865506e8952488eac3d524).

### Media

- **[clip-subtitle-video](./skills/media/clip-subtitle-video/SKILL.md)** — Clip videos and burn bilingual subtitles into MP4 deliverables.
- **[editorial-cover](./skills/media/editorial-cover/SKILL.md)** — Create concept-first editorial covers for technical writing in a consistent visual style.

### Documents

- **[clean-paper-scan](./skills/documents/clean-paper-scan/SKILL.md)** — Turn phone photos of paper documents into clean printable A4 PDFs: perspective correction, lighting normalization, handwriting erasure, de-warping, edge-grime cleanup, and verified page order.

### Writing

- **[write-blog](./skills/writing/write-blog/SKILL.md)** — Write deep-analysis blog posts in Chinese.
- **[review-blog](./skills/writing/review-blog/SKILL.md)** — Review and refine technical blog posts and bilingual editions for accuracy, capability boundaries, narrative flow, and visual alignment.
- **[translate-blog](./skills/writing/translate-blog/SKILL.md)** — Translate English technical blog posts to Chinese with glossary-driven terminology consistency.

## License

[MIT](./LICENSE)

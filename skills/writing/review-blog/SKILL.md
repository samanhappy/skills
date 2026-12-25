---
name: review-blog
description: 'Review and refine technical blog posts, architecture explainers, and bilingual editions for accuracy, depth, narrative flow, visual alignment, and engineering rigor. Triggers: 评审文章, 审稿, review article, review blog, 润色文章, 精修文章. Use when the user asks to review, critique, or polish a technical draft, PR revision, or bilingual translation before publishing.'
argument-hint: '[article file path, slug, or PR/commit reference]'
---

# Review Blog

Turn a good technical draft into a publication-grade piece that holds up under scrutiny from experienced engineers.

Review with restraint and honesty: preserve the author's voice, verify claims against primary sources, and separate high-leverage structural or factual fixes (P0) from micro-polish (P1/P2).

## Input & Context

1. Read the full target article (and its companion language edition if bilingual).
2. Inspect every referenced local diagram/cover image directly using an image-capable tool—do not guess what images contain from filenames alone.
3. Check the repository's local publishing rules (e.g., `README.md`, validation scripts, frontmatter schema, bilingual pairing requirements) before reporting engineering gate issues.

## Six-Pass Review Checklist

### 1. Primary-Source Fact Verification

Verify technical specifics against official documentation, specifications, or changelogs rather than relying on memory:

- Version numbers, release dates, and cutoff dates ("as of YYYY-MM-DD").
- Proposal / standard identifiers (SEPs, RFCs, PEPs), exact method names, HTTP headers, and payload field names.
- Lifecycle and maturity stages (`Experimental`, `Beta`, `Stable`)—explicitly distinguish a finalized proposal from a stable extension or widespread client support.
- Historical lineage: do not label an evolved or relocated capability as brand-new if it existed experimentally in an earlier revision.

### 2. Fairness & Anti-Caricature

Experienced readers disengage immediately when an article builds strawmen:

- Check every comparison against competing approaches or older designs (e.g., CLI vs. Skills vs. MCP, old vs. new protocol revisions).
- Remove caricatures or blanket dismissals (e.g., pretending CLIs cannot handle auth, or skills cannot carry scripts). Frame trade-offs around **where each approach excels and where extra encapsulation is needed**.
- Prefer calibrated engineering language ("in validated deployments", "typically requires additional integration") over absolute claims ("ready out of the box", "cannot do X").

### 3. Capability & Security Boundaries

Every technical capability needs an honest boundary:

- Separate **protocol/transport guarantees** from **application/business responsibilities** (e.g., stateless protocol ≠ stateless business logic; task contract ≠ workflow engine; event delivery ≠ execution authorization).
- Trace trust and security loops explicitly:
  - If routing or gateway headers are introduced, note server-side header/body consistency validation.
  - If remote instructions, events, or scripts are loaded, state who enforces verification, trust, and execution policy.
  - If interactive/OAuth flows exist, distinguish upstream third-party OAuth from transport/server authorization, and state whether sensitive data stays out of model context and chat logs.

### 4. Narrative Structure, Depth & Rhythm

Move the piece beyond a flat feature catalog:

- **Roadmap alignment**: Verify any opening outline ("these changes cover X, Y, Z") matches the actual section order 100%.
- **Unresolved hooks**: Every pain point raised in the introduction must be explicitly answered in the body—even if the honest answer is "the protocol mitigates part of it, and the rest still belongs to the runtime/gateway."
- **Veteran-reader blind spots**: Proactively answer the obvious "how does this differ from X we already had?" or "how do feature A and feature B interact?" questions.
- **Paradigm synthesis**: Include a brief zoom-out near the end that distills *why* the changes matter as a whole, plus a compact decision/comparison table when comparing paradigms or maturity stages.
- **Cadence variety**: Keep honest boundary reminders, but vary closing patterns across sections (alternate positive division of responsibility, operational prerequisites, and concise caveats) so consecutive sections do not all end with the same "However, this does not mean..." template.

### 5. Visual, Diagram & Table Integrity

Inspect all embedded images and tables alongside the prose:

- **Scenario alignment**: The opening example of a section should match the scenario depicted in its diagram/UI mockup.
- **No architectural ambiguity**: Check whether a diagram's layout could mislead readers (e.g., making a per-server extension look like a centralized message bus); fix the diagram or clarify explicitly in the caption.
- **Visual encoding**: If diagrams use meaningful color coding (e.g., blue = core, green = extension), surface that legend in the caption.
- **Table symmetry & utility**: Status tables should pair lifecycle stages with concrete engineering recommendations. Place stage-wide caveats (e.g., "Beta extensions may still introduce breaking changes") in a shared note rather than attaching them to only one Beta row.
- **Cover crops**: For editorial covers, verify thumbnail legibility and check both wide (`2.35:1` / `16:9`) and center-square (`1:1`) crop safety.

### 6. Bilingual / English Edition Polish (When Applicable)

When reviewing an English companion or rewrite of a Chinese technical post:

- Verify 100% factual parity with the latest source revision (no dropped caveats or stale phrasing).
- Rewrite for idiomatic flow rather than literal translation; fix awkward closing idioms and keep parallel active/passive voice across rhetorical questions.
- Keep singular/plural agreement consistent for protocol or extension proper nouns (e.g., `Tasks` / `Events` as singular extension names).
- Add a brief `(in Chinese)` courtesy note when linking to Chinese-only external references.
- Check `description` length so list cards and social previews do not truncate awkwardly.

## Output Format

Deliver the review in concise, structured sections (matching the user's language):

1. **Strengths** — 2–3 specific things already working well (so revisions do not accidentally break them).
2. **Prioritized Findings**:
   - **P0 (Structural / Factual / Logic)** — must-fix issues affecting accuracy, narrative arc, or credibility.
   - **P1 (Technical Precision & Visual Alignment)** — meaningful clarity, security-boundary, or text-diagram improvements.
   - **P2 (Micro-Polish & Publishing Gate)** — phrasing rhythm, metadata length, bilingual pairing, and repo validation checks.
3. **Next Step** — Offer to apply the agreed edits directly rather than rewriting unprompted.

For every finding, cite the exact section/line and give a concrete suggested revision.

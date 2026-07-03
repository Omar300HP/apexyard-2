---
name: redesign-screen
description: Repeatable workflow to redesign a screen or view (new or existing) — map the code, get a real-token mockup approved, then implement it pixel-perfect + backend-wired + i18n + tested, through Rex review to the CEO merge gate.
argument-hint: "<screen/view name> [--project <name>]"
allowed-tools: Read, Grep, Glob, Bash, Write, Edit, Agent, Artifact
effort: high
---

# /redesign-screen — Screen Redesign Workflow

An end-to-end, repeatable process for redesigning a single screen/view — a fresh design for a new screen, or a re-do of an existing one. It exists because a good screen redesign is not "edit the JSX"; it's *map → approve a mockup → implement faithfully against the real design system → verify it actually runs → review → merge gate*. Skipping the map or the mockup produces off-system, off-brand work; skipping real-build verification ships green tests that crash on-device.

## When to use

- "Redesign the home / settings / checkout screen" (new look, same or new IA)
- "Make screen X pixel-perfect to this mockup / brand"
- "Modernise this old screen" (polish or full redesign)

## When NOT to use

- A one-line copy/style tweak on an existing screen → just edit it.
- A brand-new **feature** (not primarily a visual screen) → `/feature` then build.
- A multi-page **flow** preview before any design exists → `/journey` (HTML journey map). Come back here to build a specific screen.

## The one rule that governs everything

**Do not write implementation code until the CEO approves a mockup, and do not merge without an explicit per-PR CEO nod.** Everything below is scaffolding around those two gates. Violating the letter (e.g. "I'll just start the tokens while they look at the mockup") violates the spirit — the mockup is what alignment is *for*.

---

## Phase 1 — Scope & brand (brainstorm)

Pin three things before touching anything:

1. **Target + ambition** — which screen, and is this *polish* (keep structure, restyle) or *redesign* (rework the layout/IA)? Offer the cheaper option first.
2. **Brand direction** — is there a brand sheet/logo/palette? The single highest-leverage question is usually "keep the current colours or apply the real brand?" — one token change re-skins everything.
3. **Success criteria** — what the screen's job is, and what states it must handle (loading, empty, error, populated).

Use `superpowers:brainstorming` if the ask is vague. Don't over-interview a clear ask.

## Phase 2 — Map the codebase (Explore agent)

Before designing, know what you're building against. Spawn an **Explore** agent (read-only) to return a precise integration map — do NOT skip this; it's what makes the implementation reuse existing systems instead of forking them. Ask it for, with `file:line` references:

- **Design tokens / theme** — where colours, spacing, typography, elevation live (the single source you'll extend, not bypass).
- **i18n** — the localization stack, namespace convention, locale files, and the *exact* pattern to add new strings (+ any key-check script).
- **Navigation** — how the screen is registered/reached; whether adding tabs/stacks needs a new dependency.
- **The screen's data** — the service functions + endpoints for every datum shown, plus the signals for empty/new states (prefer a *lifetime* "has any" signal over a windowed count — see Common Mistakes).
- **Safe-area / responsiveness** — how insets are handled today.
- **Tests** — the test runner, how the service layer is mocked, any render helper, and the coverage thresholds.

## Phase 3 — Mockup → approval (hard gate)

Produce a **self-contained visual mockup** the CEO can look at and approve, and **iterate on it, not the code**.

- Load the `artifact-design` skill, then publish an HTML **Artifact** — device-framed, theme-aware, built from the **real tokens + real brand** (blocked font CDNs → use the platform/system stack). Use **real sample content**, never lorem.
- Show **before → after** and a short rationale (what changed + why). Cover every state (loading / empty / error / populated) and any variants (e.g. new-user vs returning).
- Fold in real brand assets when provided; redraw a logo faithfully if you only have an image, and offer to swap the exact SVG later.
- Iterate quickly on the CEO's tweaks (palette, layout, states). **Only proceed on an explicit "go".**

Related: `/journey` for multi-page flow previews; this phase is single-screen fidelity.

## Phase 4 — Decisions & ticket

On approval, before code:

- **AgDRs** (`/decide`) for any real decision surfaced by the map — especially a **new dependency** (a nav lib, an SVG/vector lib), a new pattern, or a nav-architecture change.
- **File the ticket** in the project's tracker (`/feature` / `/task`, or the project's tracker directly) with acceptance criteria covering: pixel-fidelity, responsiveness, backend-wired (no mocks), i18n, tests. Note what it supersedes/absorbs.
- `/start-ticket <id>`; create the feature branch.

## Phase 5 — Implement, in this order

Order matters — the token layer ripples, so it goes first; tests go last.

1. **Brand tokens** — extend the *single* token source (colours, elevation). Changing one brand token re-skins the app; that's the point. Don't hardcode hexes in components.
2. **i18n** — add the screen's namespace (all locales, in parity); no hardcoded UI copy. Register it and pass the key-check.
3. **Components** — small, focused, presentational where possible; reuse existing components; delete/replace rather than fork duplicates.
4. **The screen** — compose the components; model state as a **real tri-state** (loading skeleton / empty / error / data). **Never fabricate placeholder data on error** to force a layout — show an explicit unavailable state.
5. **Navigation + safe-area** — wire real navigation; give custom bars the bottom safe-area inset.
6. **Backend wiring** — real service calls, **no mocks in shipped code**; derive empty/new-user states from *true* signals.
7. **Tests** — component + screen tests to the project's coverage thresholds; assert each state and the localized output.

## Phase 6 — Verify beyond unit tests (the load-bearing lesson)

**Green unit tests do not mean the screen works.** Unit tests mock navigation and the service layer, so they never exercise the real module graph, dependency versions, or bundler — exactly where redesigns break on-device. So, in addition to `typecheck + lint + i18n-check + tests(+coverage)`:

- **Run a real build/bundle** for the target platform and confirm it produces output, not just that tests pass.
- **Align dependency versions** to the platform/SDK when you add or bump anything (peer-lockstep, SDK-pinned native modules, a single bundler version). See the companion below.
- **On-device / dev-server smoke** when possible — the CEO's "test locally first" habit catches the class of failure tests can't.

**REQUIRED SUB-SKILL when the target is React Native / Expo:** `/redesign-expo-screen` — the concrete dependency-alignment, single-Metro, safe-area, and real-bundle checks for that stack.

## Phase 7 — PR → Rex review loop

- Open the PR with a **narrative summary** (what changed + why it matters) + **Glossary**; link the ticket, the mockup, and any AgDRs.
- Run `/code-review` (Rex). Address findings, then **re-run** — every new commit invalidates the SHA-matched review marker, so a fix means another Rex pass. Loop until Rex is clean with no outstanding comments.
- **Halt at the per-PR CEO merge gate.** Never self-merge; `/approve-merge <pr>` is the CEO's, on an explicit per-PR "approved" — plan-level "go" is not merge approval.
- If the target repo has **pre-existing red CI** unrelated to your change, the framework rule is fix-it-first — but keep those fixes in tightly-scoped, clearly-labelled commits, and never mask a real failure just to go green (understand *why* it's red first).

## Phase 8 — Cleanup

- **Delete** the components/tests your redesign replaced (dead code); confirm nothing references them.
- If the redesign **drops a feature** (a tile, a section), don't lose it silently — re-home it elsewhere or file a follow-up ticket, and say so in the PR.

---

## Common mistakes (from real redesigns)

| Mistake | Do instead |
|---|---|
| Start coding before the mockup is approved | Mockup + explicit "go" first — it's the alignment gate |
| Hardcode brand hexes in components | Extend the token source; components read tokens |
| "Tests pass, ship it" | Also run a **real build** + on-device smoke — mocked tests miss bundler/version/runtime crashes |
| Fabricate `{0}`/placeholder data on a fetch error | Explicit loading/empty/**error** tri-state; never render forged data as fact |
| Classify "new user" from a **windowed** count (this/last month) | Use a **lifetime** "has any" signal — an idle returning user reads 0 in a window |
| Fork the existing tile/component into a near-copy | Reuse it, or delete the old one when you replace it |
| Custom bottom bar with a fixed height | Add `insets.bottom` — a fixed height defeats the framework's safe-area handling |
| Self-merge once tests are green | Halt at the CEO merge gate every time |
| Leave the old components as dead code | Delete them; re-home dropped features via a ticket |

## Cross-references

- `superpowers:brainstorming` (Phase 1) · `artifact-design` + `/journey` (Phase 3)
- `/decide` + `/feature` + `/start-ticket` (Phase 4)
- `/redesign-expo-screen` (Phase 6, React Native/Expo) · `/code-review` + `/approve-merge` (Phase 7)

---

*Part of [ApexYard](https://github.com/me2resh/apexyard) — multi-project SDLC framework for Claude Code · MIT.*

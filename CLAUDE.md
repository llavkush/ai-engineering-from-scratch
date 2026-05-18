# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A curriculum, not an application. 20 phases / 428 lessons teaching AI from raw math up
through autonomous agents. Primary language is Python; some lessons add TypeScript, Rust,
or Julia. Three top-level artifacts work together:

1. **The lesson tree** under `phases/<NN>-<phase-name>/<NN>-<lesson-name>/` — the actual
   teaching content. Every lesson is self-contained.
2. **`README.md` + `ROADMAP.md` + `glossary/terms.md`** — these are *not just docs*. They
   are the source data for the website (see "The build pipeline" below).
3. **`site/`** — a hand-rolled static site (no framework) that gets deployed to Vercel.
   The build step parses the markdown above into `site/data.js`, which the static HTML
   pages load at runtime.

## The build pipeline (read this before editing README, ROADMAP, or glossary)

`site/build.js` is a markdown parser. It walks `README.md`, `ROADMAP.md`, and
`glossary/terms.md` and regenerates `site/data.js`. The parser is strict — it pattern-matches
on specific markdown shapes. Break the shape, break the site.

Patterns that MUST stay intact:

- **Phase headers in `README.md`**: either `### Phase N: Name \`X lessons\`` or
  `<summary><b>Phase N — Name</b> ... <code>X lessons</code> ... <em>Description</em></summary>`.
- **Lesson tables in `README.md`**: column header must be exactly `| # | Lesson | Type | Lang |`
  (capstone tables use `| # | Project | Combines | Lang |`). The `Lang` column accepts plain text
  (`Python, TypeScript`) or the emoji flags `🐍 🟦 🦀 🟣 ⚛️` — both are parser-equivalent.
- **ROADMAP status glyphs**: `✅` (complete), `🚧` (in-progress), `⬚` (planned), on both phase
  headers (`## Phase N: Name — ✅`) and lesson rows. Do not substitute text for these glyphs.

Workflow after editing any of those files:

```bash
node site/build.js
# git diff site/data.js should show only the timestamp change if your edit was structural-safe
```

Vercel runs the same command (`vercel.json` → `buildCommand: "node site/build.js"`,
`outputDirectory: "site"`, no install step).

## Lesson anatomy

Every lesson lives in `phases/<NN>-<phase-name>/<NN>-<lesson-name>/` with this shape:

```
NN-lesson-name/
├── code/        runnable implementations (main.py, optionally main.ts / main.rs / main.jl)
├── docs/
│   └── en.md    lesson narrative — required. Translations go in same folder as zh.md, ja.md, etc.
├── notebook/    optional Jupyter exploration
├── outputs/     reusable artifacts: prompt-*.md, skill-*.md, agent-*.md, mcp-*.md
└── quiz.json    optional, consumed by /check-understanding
```

Lesson docs follow a fixed six-beat structure: **MOTTO → PROBLEM → CONCEPT → BUILD IT →
USE IT → SHIP IT** (then Exercises, Key Terms, Further Reading). The *Build It / Use It*
split is the spine of the curriculum: implement from raw math first, then show the framework
doing the same thing. Don't flatten this.

Use `scripts/scaffold-lesson.sh <phase-dir> <lesson-slug> [title]` to create a new lesson —
it sets up the folders, prefills `docs/en.md` from `LESSON_TEMPLATE.md`, and prints the
ROADMAP row + commit message you need next. Lesson slugs must match `NN-kebab-case`.
After scaffolding, add the corresponding row to `ROADMAP.md` (and the `README.md` phase
table) so the website picks it up.

## Output artifacts

Files under any `outputs/` folder (and the top-level `outputs/` index) follow a frontmatter
contract:

```markdown
---
name: <slug>
description: <one line>
phase: <N>
lesson: <NN>
# skills also have: version, tags
---
```

Categories: `prompt-*.md`, `skill-*.md`, `agent-*.md`, `mcp-*.md`. These are designed to be
installed into SkillKit / Claude / Cursor / Codex — keep them runnable and self-contained.

## Code style conventions specific to this repo

- **No comments in code files.** The docs do the explaining. If a file needs commentary,
  put it in `docs/en.md`. (This is repo policy from `CONTRIBUTING.md`, not a generic
  preference — many existing lessons rely on it.)
- **Build from scratch first, framework second.** Don't import PyTorch into a lesson
  whose point is to derive backprop by hand.
- **Best language for the job.** Lessons can use Python, TypeScript, Rust, or Julia.
  Don't force Python where another language fits better — the curriculum is multi-language
  by design.
- Each code file must run as-is against the dependencies in the root `requirements.txt`
  (or a lesson-local equivalent if it needs more).

## Running things

```bash
# Python deps (one env for the whole repo)
pip install -r requirements.txt

# Run any lesson's code directly — no test runner, no central entry point
python phases/01-math-foundations/02-vectors-matrices-operations/code/main.py

# Build the site after editing README / ROADMAP / glossary
node site/build.js

# Scaffold a new lesson
scripts/scaffold-lesson.sh 05-nlp-foundations-to-advanced 30-new-lesson-slug "Pretty Title"
```

There is no test suite, no linter config, and no central CLI — lessons are validated by
running their code directly.

## Built-in Claude/SkillKit integrations

`.claude/skills/` ships two skills the user can invoke:

- `/find-your-level` — 10-question placement quiz that maps the learner to a starting phase.
- `/check-understanding <phase>` — per-phase quiz; reads `quiz.json` files from lessons in
  that phase.

If you add a new phase or significantly restructure lessons, the phase map inside
`.claude/skills/check-understanding/SKILL.md` may need updating.

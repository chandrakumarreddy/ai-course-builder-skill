# Course Builder

Turn any topic into a complete, interview-ready course — deep lessons with diagrams,
per-module quizzes, ramped projects ending in a hard capstone, and an optional study plan —
then compile everything into a **single, self-contained, offline HTML library** you open by
double-clicking. No server, no network, no build step for the learner.

It has two parts:

| Part                   | What it is                    | What it does                                                                  |
| ---------------------- | ----------------------------- | ----------------------------------------------------------------------------- |
| `course-builder.skill` | A Claude Code skill           | Teaches Claude **how to generate** a course (instructions, pedagogy, schema). |
| `course-builder.zip`   | A `uv`-managed Python project | **Builds** generated course files into `library.html` and validates them.     |

The golden rule: **generate from inside the project folder** so new courses land in your
`courses/` directory, not inside the skills folder.

---

## 1. One-time setup

### Install the skill (so Claude Code can generate courses)

```bash
unzip -o course-builder.skill -d ~/.claude/skills/
# → ~/.claude/skills/course-builder/SKILL.md
```

### Set up the project (so you can build and view courses)

This project uses [uv](https://docs.astral.sh/uv/) (Python 3.9+; uv fetches an interpreter if
needed).

```bash
unzip course-builder.zip -d ~/projects     # → ~/projects/course-builder
cd ~/projects/course-builder
uv sync                                     # creates .venv, installs deps + the CLI
uv run pytest                               # optional: sanity check (should pass)
```

---

## 2. Generate a course

1. Launch Claude Code **from the project folder** (this is the one gotcha):

   ```bash
   cd ~/projects/course-builder
   claude
   ```

2. Ask in plain language — the skill triggers automatically:

   > "Create an intermediate course that gets me interview-ready on PostgreSQL performance
   > tuning. I have ~4 hours a week."

   If it doesn't pick the skill up, say **"use the course-builder skill"** explicitly.

This writes a new `courses/<slug>/` folder: a `course.json` manifest plus one markdown file
per lesson. You can hand-edit any of it afterward.

---

## 3. Build and open the library

```bash
uv run course-builder build courses/        # → courses/library.html
```

Double-click `courses/library.html`. It opens in your browser and runs **fully offline** —
all CSS, JS, the markdown renderer, and course data are inlined into the one file. Your
progress, quiz scores, notes, review schedule, and certificate live in the browser's local
storage on that machine.

Re-run `build` whenever you add or regenerate a course, then reload the page.

---

## 4. Commands

```bash
uv run course-builder build courses/                 # compile all courses → library.html
uv run course-builder validate courses/              # validate manifests + show content warnings
uv run course-builder validate courses/ --strict     # FAIL the build if any lesson is too thin
uv run course-builder new my-topic                   # scaffold a blank course to fill in by hand
```

Run `validate --strict` before sharing a course — it enforces a content floor (a hard minimum
of real prose per lesson) and warns about missing pitfalls, examples, quiz questions, etc.

A legacy shim is kept: `uv run python scripts/build_library.py courses/` equals
`uv run course-builder build courses/`.

---

## 5. What's in a course

```
courses/
└── <slug>/
    ├── course.json          # manifest (validated against the JSON Schema)
    ├── <slug>.course.json    # portable bundle (manifest + lesson bodies), written by build
    └── lessons/
        ├── m1l1.md
        └── ...
```

- **Modules → lessons → a quiz each.** Lessons are deep by design: a mental model, worked
  examples (including broken-then-fixed), pitfalls, a hands-on "Try it", an interview lens, and
  a closing question.
- **Diagrams, callouts, and inline checks** are authored right in the lesson markdown
  (inline SVG / stepped ` ```diagram ` players, `> **Note:**` callouts, ` ```check ` toggles).
- **Projects (5+)** ramp from beginner to a single **hard capstone**, each with an
  `interviewAngle`.
- **Optional** `studyPlan` (week-by-week schedule) and `nextSteps` (what to learn next).

The full authoring contract is documented in:

- `references/pedagogy.md` — how to write good lessons (the substance bar, teaching approach).
- `references/output-format.md` — exact file shapes, diagram/callout/check syntax.
- `src/course_builder/data/course.schema.json` — the machine-checked schema.

---

## 6. What the library viewer gives the learner

All offline, all per-device:

- **My Learning** gallery and a **Dashboard** (streaks, lessons/projects done, cards mastered).
- Per-course tabs: **Outline · Map · Projects · Review · Notes · Certificate**.
- **Lesson reader** with diagrams, callouts, inline checks, and a "copy lesson + question"
  tutor bridge.
- **Interactive quizzes** with scoring.
- **Spaced-repetition Review** (SM-2) built from quizzes + any highlights you turn into cards.
- **Notes & highlights**: select lesson text to highlight or annotate; a "My notes" digest.
- **Projects** workspace with a definition-of-done checklist, and a **completion certificate**.
- **Import**: drag a `<slug>.course.json` bundle onto My Learning to add a shared course.

---

## 7. Troubleshooting

- **`validate --strict` fails on a lesson** → it's below the content floor. Expand it with
  substance (mental model, a second example, pitfalls) and re-run. Expected on first drafts.
- **`uv: command not found`** → install uv (`curl -LsSf https://astral.sh/uv/install.sh | sh`)
  or fall back to `pip install -e .` then `course-builder build courses/`.
- **Import errors on `uv sync`/build** → run from the project directory (the one with
  `pyproject.toml`), not its parent.
- **Schema error on build** → the message names the field and course; fix `course.json` to
  match the schema (common causes: fewer than 5 projects, an id not matching its pattern).
- **The skill doesn't trigger in Claude Code** → say "use the course-builder skill", and make
  sure it installed to `~/.claude/skills/course-builder/`.
- **Generated files landed in the skills folder** → you launched Claude Code from the wrong
  directory; `cd` into the project first.

Builds are idempotent — it's always safe to re-run `build`.

---

## 8. Project layout

```
course-builder/
├── SKILL.md                     # the skill Claude Code reads to generate courses
├── README.md                    # this file
├── plan.md / features.md        # roadmap, changelog, feature notes
├── pyproject.toml / uv.lock     # uv-managed deps + the `course-builder` CLI
├── references/                  # pedagogy.md, output-format.md (authoring contract)
├── src/course_builder/          # loader, validation, lint, rendering, CLI, viewer assets
│   ├── data/course.schema.json  # the course JSON Schema
│   ├── templates/ static/       # Jinja2 templates + viewer CSS/JS (inlined at build)
├── courses/                     # your courses live here → library.html is built here
└── tests/                       # pytest suite
```

Built with Claude Code. Rebrand the viewer (name, accent color in `static/app.css`) before
distributing.

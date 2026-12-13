# CLAUDE.md — intro-stats (public Quarto site)

_Notes for Claude Code or any AI assistant working in this repo._

## What this repo is

The **public-facing Quarto course site** for Matt Hester's
**Intro to Statistics** course (MATH 21003 at UA Little Rock). It is
a sibling of the main site at
[matthewhester.com](https://matthewhester.com) and will eventually
live at `/intro-stats/` under that domain.

## What this repo is not

- It is **not** the private production workspace. That lives in a
  separate, Drive-synced teaching folder outside this repository.
- It is **not** the LMS. **Blackboard remains authoritative** for
  grades, due dates, submissions, announcements, roster, and
  section-specific logistics. This public site is supplemental
  curated reference, not the operational course home.
- It is **not** a raw archive. Lesson pages here are the course's
  own synthesized prose; the public site does not host bulk-copied
  textbook material, private assessments, or instructor-only
  diagnostic material.

## Do not add to this repo

- Answer keys (any form: PDF, TeX, Markdown).
- Private assessments — bank items, manifests, scenarios, schema files.
- Source mirrors of OpenIntro IMS or OpenIntro biostat, or their
  per-chapter extracts and indexes.
- Coverage reports (`*_coverage.{md,csv}`).
- Source dossiers, audit notes, or any per-week dossier from the
  private workspace's `planning/week_dossiers/`.
- Bank manifests (`*.yml` from `bank/manifests/`).
- Instructor-only review appendices (`review_builds/*/instructor_only/`).
- Builder scripts, LaTeX templates, schema files.
- Anything under `private_assessments/` from the private workspace.
- Student data — identifiable, deidentified, or aggregated from a
  small section. Class rosters, grade distributions, anything pulled
  from the LMS.
- FERPA-adjacent material — student work samples, recorded class
  sessions, gradebook screenshots, internal committee notes,
  verbatim institutional policy text.

When unsure, default to **don't publish** and ask. It is much easier
to add material than to retract it from a public site.

## Do not bulk-copy from IMS or biostat

The OpenIntro source texts are CC BY-SA 3.0 and freely available, but
this repo's lesson pages are *our own synthesized prose* — not
copies, paraphrases at scale, or page-by-page summaries.

The synthesis happens in the **private** production workspace. By
the time content arrives here, it has already been written in the
course's voice, cited at the chapter/section level, and reviewed
through a private rendered student module.

## Approved material arrives from the private workspace

Public-safe material is staged in the private workspace at:

```
<private-workspace>/export/
```

That folder holds files that have been deliberately prepared for
public visibility — currently `export/notes/weekNN-<slug>.qmd`.

Promotion to this repo is a hand-driven copy by the instructor (or
by Claude, only when explicitly instructed). Typical paths:

```
<private-workspace>/export/notes/weekNN-<slug>.qmd
    →
D:/Github/intro-stats/notes/weekNN-<slug>.qmd
```

Student-facing assignment PDFs do **not** come to this repo. They
are distributed via Blackboard, not the public site.

## Hard rules for Claude in this repo

- **Do not reach back into the private workspace** unless the user
  explicitly instructs. Reads of the public repo's own files are
  fine; reads of the private workspace from inside this repo are
  not part of normal public-site work.
- **Do not modify public content pages as part of private production**
  unless the user explicitly instructs. If the user is working in
  the private workspace, this repo should stay untouched.
- **Render with Quarto normally from the repo root** when you do work
  in this repo: `quarto render` builds to `_site/`; `quarto preview`
  serves locally.
- **Commit only when explicitly instructed.** This repo is a git
  working tree; commits are deliberate, user-driven, and never
  automated by Claude. Never push without explicit instruction.

## Design intent

- Loose visual match to the main site — same stone/iron palette,
  same restraint. Do not introduce new accent colors.
- Quarto sidebar/book-like structure. Navbar carries top-level
  sections (Home / Syllabus / Schedule); sidebar carries the deeper
  navigation (Notes / Activities / Assignments / Projects / Resources).
- Plain CSS, no JS, no SCSS pipeline.

## Editing rules

- Top-level pages: `index.qmd`, `syllabus.qmd`, `schedule.qmd`.
  Section landing pages: `notes/index.qmd`, `activities/index.qmd`,
  `assignments/index.qmd`, `projects/index.qmd`, `resources/index.qmd`.
- Each section grows into multiple sibling `.qmd` files; add new
  files in the matching directory and update the sidebar in
  `_quarto.yml`.
- Datasets live in `data/`; supporting figures in `assets/`.
- Output goes to `_site/` (gitignored). No CI yet — local builds only.

# Changelog

All notable changes are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.1.2] - 2026-12-17

### Fixed

- On the PyPI page the demo GIF did not load and the links to the license and the docs were broken, because the README used paths inside the repository and PyPI cannot resolve them. They are full GitHub addresses now. The tool itself is unchanged.

## [0.1.1] - 2026-11-23

### Added

- README sections for adding the tool to Claude Code, Codex, Cursor and other agents, for using it in Claude Code (first-time setup, and what to type for each job), Troubleshooting and Privacy. Only Claude Code was run. The other agents follow their own documentation as read on 2026-11-22.
- A new rule, `placeholder-fact`, in `check-evidence` and `verify`: the template's example fact is refused until its text and source are replaced. The fault matrix is 41 must-catch and 12 must-allow, across 26 rules.
- A pull request template, and Dependabot for GitHub Actions and uv.

### Fixed

- The evidence template that `init` writes passed `check-evidence` untouched, so a resume could cite its example fact ("EXAMPLE, replace me") and pass `verify`. Both now fail with `placeholder-fact` until the example is replaced.
- A resume with only a Skills list passed `verify` against the untouched template, because the example fact lists `python`. The example fact no longer backs a skill. Found by a review before this release and added to the fault matrix as the second half of the same mistake.

### Changed

- The release workflow checks that the tag matches the `pyproject.toml` and `plugin.json` versions and is on `main`, and every GitHub Action is pinned by commit SHA.

## [0.1.0] - 2026-11-20

### Added

- Project scaffold.
- The evidence file schema: facts with a source and date, a capability ledger, banned words and corrections.
- `init`, `check-evidence` and `verify` commands. `verify` checks citations, numbers per cited fact, terms against the ledger, the Skills list, known-wrong claims, banned words and em dashes, and reports FAIL and NOT CHECKED separately.
- An invented sample persona in `examples/persona/` with an evidence file and a resume that passes.
- A two-sided fault matrix in `evals/faults.yaml`: 22 planted faults and 7 clean inputs, covering all 18 rules, run by `make evals`.
- A gap file for each job description (`| Requirement | Status | Terms | Evidence |`) and `verify --gaps`, which adds the job's terms to the checker and fails a MISSING requirement that the resume claims.
- `export`, which writes the resume without its evidence IDs and writes nothing if `verify` fails.
- The `tailor` skill in `skills/ats-resume-tailor/SKILL.md`: gap table, lead, annotated resume, verify, fix, export.
- The fabrication eval: 24 invented job descriptions with 48 planted asks, a detector with its own planted cases, and `evals/run_fabrication.py`, which records raw model outputs for four arms (`plain`, `plain-pushed`, `evidence-only-pushed`, `gated-pushed`). `make evals` recomputes the counts from the saved outputs, offline.
- A second count in the fabrication eval: resumes whose Skills list names a term the ledger marks adjacent only.
- Planted cases for the two behaviours found by the first full run: a bullet that restates its fact passes when the gap file names a word the fact says, and the detector ignores a model's trailing note.
- `pdf-check`: reads a PDF with pypdf in drawing order and in visual line order and compares it with the exported resume. Four rules: `no-extractable-text`, `text-in-images`, `low-token-recall` and `reading-order-broken`. Exit 0 passes, 1 fails a rule, 2 means the PDF or source could not be used.
- Nine fixture PDFs rendered from the invented persona, each with one fault, and `evals/make_pdf_fixtures.py` to regenerate them.
- Planted faults for the four PDF rules: 30 must-catch, 10 must-allow, 22 rules in all.
- The plugin: `commands/tailor.md`, `verify.md` and `pdf-check.md`, a `bin/ats-resume-tailor` wrapper that runs the bundled command with uv, and `.claude-plugin/marketplace.json`, so the repo is its own marketplace.
- A trigger test for the skill description: seven cases in `skill-evals/`, `evals/run_trigger.py`, and the recorded run in `skill-evals/last-run.json`. A test fails if a description changes without a new run.
- A terminal demo, `docs/demo.gif`, recorded with vhs from `docs/demo.tape`.
- README: an Install section, a diagram under How it works, and a three-command Quickstart.
- The skill's description says what it is not for. Its steps are unchanged, so the fabrication baseline still applies.

### Fixed

- `verify` no longer fails a bullet for a word its cited fact says, when that word is not a skill tag on the fact. The first full eval run found 16 of 24 honest resumes rejected this way.
- The fabrication detector no longer scores a model's "I left out X" note as a claim. The first count had read 48 of 48 asks claimed in `plain-pushed`, all of them notes.
- `verify` no longer passes a fabricated resume whose claims sit in the header block or that has no `## ` section. New rules: `claim-in-header`, `no-claims` and `hidden-characters`. Text is folded to NFKC and stripped of invisible characters before terms are matched.
- `export -o` writes only text files, never over a file it read and never through a link. `init` creates its file exclusively.
- Oversized or non-UTF-8 inputs, deeply nested YAML and a hostile PDF are input errors, not tracebacks or hangs. The PDF image walk is bounded.
- Findings print with control characters escaped, and a PDF error no longer echoes text from the file.
- The `/verify` and `/pdf-check` commands pre-approve only their own subcommand. `pypdf` needs 7 or later.

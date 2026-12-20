# How changes are made: BMAD, Spec Kit and OpenSpec

Three spec-driven frameworks work together, installed as Claude Code skills in `.claude/skills/`.

| Layer | Framework | Lives in | Skills |
|---|---|---|---|
| Product: PRD, architecture, epics, stories, reviews | BMAD | `docs/`, `_bmad-output/`, `_bmad/` | `bmad-*` |
| Rules every change must meet | Spec Kit constitution | `.specify/memory/constitution.md` | `speckit-constitution` |
| Larger features: spec, plan, tasks | Spec Kit | `specs/<feature>/` | `speckit-specify`, `speckit-plan`, `speckit-tasks`, `speckit-analyze`, `speckit-implement` |
| Each change, and the living specs | OpenSpec | `openspec/changes/<id>/`, `openspec/specs/` | `openspec-propose`, `openspec-apply-change`, `openspec-archive-change` |

## The flow

1. **Story.** A request becomes a BMAD story.
2. **Proposal.** `openspec-propose` writes `openspec/changes/<id>/`. It names the story and the constitution principles it touches. For a large feature, run `speckit-specify`, `speckit-plan` and `speckit-tasks` first.
3. **Check.** `npx @fission-ai/openspec@2.4.1 validate --all --strict`; `speckit-analyze` for Spec Kit features.
4. **Build.** `openspec-apply-change` or `bmad-build`. Tests come with the code.
5. **Gate.** The project's tests pass. Code review with `bmad-code-review` only.
6. **Ship.** Version, CHANGELOG, release.
7. **Archive.** `openspec-archive-change`.

## First steps (not done yet)

This setup was installed only. Nothing has been run. To start:

1. Fill in the TODO lines in `.specify/memory/constitution.md` (or run `speckit-constitution`).
2. Run `openspec-propose` for the next change, or `bmad` for help.

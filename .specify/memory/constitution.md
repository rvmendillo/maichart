# maichart Constitution

## Core Principles

### I. Spec before code
Every change starts as a BMAD story, then an OpenSpec change checked against this constitution. Larger features also get a Spec Kit feature folder (`specs/<n>-<name>/`).

### II. Tests gate every change
A change ships only when the project's tests pass. New behaviour comes with tests.
TODO(project): name the test command and the coverage target.

### III. Privacy
User data stays on the device unless the user chooses to share it. No personal details in logs, commits or third-party requests. Secrets never enter the repository or CI logs.

### IV. Code review
Code review uses BMAD only (`bmad-code-review`).

### V. Project principles
TODO(project): add the rules specific to this project (platforms, performance budgets, licences).

## Governance
This constitution overrides other practice. Amendments need a version bump and a note in the change that made them.

**Version**: 0.1.0 | **Ratified**: TODO | **Last Amended**: 2026-12-20

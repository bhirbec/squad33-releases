# Changelog

## 0.20.0 — 2026-12-02

- One ticket can change several repositories: file it with `repository: "multiple"` and a `repos` list in merge order, and the coding workflow makes one worktree and its pull requests per repository and merges them in that order.
- A resumed run is told how the previous one ended: its stop reason, its last message, and the last command it saw finish or left running (`{{last_run}}`).
- The coding workflow's new Checks section keeps test runs scoped to the change and runs heavy suites one at a time on the machine.
- Your workflow file is never overwritten: to get the new texts, open Admin → Workflow and use "Use shipped text" on a stage.

## 0.17.0 — 2026-09-14

- Report a bug from the app, and read what changed in each release, both from the footer.
- A ticket comment can be deleted.
- Onboarding checks Claude Code by asking it, says what is wrong when it is not ready, and re-checks on its own.
- Onboarding shows its five steps as rows, each marked when reached.
- Sign-up and onboarding steps are counted, so we can see where people get stuck.
- A rebase interrupted by a worker restart comes back as a rebase, not a resume.

## 0.16.2 — 2026-09-08

- A voice session holds the Mac out of idle sleep, so a walk no longer ends when the display does.

## 0.16.1 — 2026-09-08

- The mic keep-alive no longer whistles on the phone.

## 0.16.0 — 2026-09-08

- Sign-in gates the app.
- The tunnel channel is TLS.

## 0.15.0 — 2026-09-04

- The pairing step registers on arrival.

<!-- backlog-format: 4 -->
# purnell-maneuver-runs notes

What git can't show: facts, and dated decisions, that are not a how-to (those go in `AGENTS.md` or `CONTRIBUTING.md`). A design decision with long reasoning still gets its own decision record, and its line here links to it. Only the maintainer's backlog-sync PRs (titled `chore(backlog):`) edit this file.

- **A batch is never edited.** Each batch is checked against its own `SHA256SUMS`, so a changed file would break the recount. A correction is a new batch with a new tag.
- **Git must not change line endings under `pilot/`.** The checksums cover the exact bytes, so `.gitattributes` turns conversion off there.

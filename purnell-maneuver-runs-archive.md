<!-- backlog-format: 4 -->
# purnell-maneuver-runs archive

Closed work, newest first. Open work is in [purnell-maneuver-runs-backlog.md](purnell-maneuver-runs-backlog.md). Only the maintainer's backlog-sync PRs (titled `chore(backlog):`) edit this file. The Release column is optional: a repo that does not tag releases leaves it out.

| # | Closed | Item | What wrapped up | Shipped in | Release |
|---|---|---|---|---|---|
| <a id="ru-1"></a>RU-1 | 2026-12-13 | Tag the pilot batch | The release `pilot-1` fixes the 300 runs and the script that recounts them. On a fresh clone of that tag, `python recount.py` prints the counts in `README.md`. | Tag and release page, read back on 2026-12-13 | [pilot-1](https://github.com/kphutt/purnell-maneuver-runs/releases/tag/pilot-1) |

<!-- sample
Sample row (copy it for the first closed item; its anchor is the lowercase ID):

| <a id="ru-1"></a>RU-1 | YYYY-MM-DD | Move the backlog into the repository | One plain line on what changed. | [#NNN](https://github.com/kphutt/purnell-maneuver-runs/pull/NNN) ([abc1234](https://github.com/kphutt/purnell-maneuver-runs/commit/<full-hash>)) | Unreleased |

Release is optional, for a repo that tags releases. It reads Unreleased until a tag contains
the row's commit (`git merge-base --is-ancestor <commit> <tag>`), then links that version's
CHANGELOG heading. The CHANGELOG stays the release record; this file links to it and never
copies its text.

Work with no PR names where the change can be seen, for example "Repository settings,
read back on YYYY-MM-DD".
-->

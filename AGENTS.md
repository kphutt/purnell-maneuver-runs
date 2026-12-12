# Working in this repo

This repo holds the raw records of agent runs and one script that recounts them. The lab that made
them is [purnell-maneuver](https://github.com/kphutt/purnell-maneuver).

## Rules

- Never edit, add or remove a file in a published batch, such as `pilot/`. A correction is a new batch.
- A batch is made only by `lab/publish/stage_runs.py` in purnell-maneuver, which redacts it. Never copy
  run folders in any other way.
- `recount.py` uses the Python standard library only and runs no model.
- A number in `README.md` comes from the script's output. A test compares the two.

## Checks

Run these before a pull request. CI runs the same ones.

```sh
python recount.py
python -m unittest
python scripts/check_backlog.py purnell-maneuver-runs RU .
gitleaks git --no-banner --redact --config .gitleaks.toml --log-opts=--all
```

Install the local hooks once per clone: `pre-commit install`.

After a change to `recount.py`, also run the mutation tests by hand. They break one line at a time and fail if
no test notices. They need [uv](https://docs.astral.sh/uv/), and their settings are in `poodle.toml`:

```sh
uv run --project scripts/mutants-py --locked poodle
```

## Backlog

Open work is in [purnell-maneuver-runs-backlog.md](purnell-maneuver-runs-backlog.md). Only a `chore(backlog):` pull request edits the three
backlog files.

Every pull request body ends with one `Closes:` line. It names each row the change finishes, or says
none and gives the reason:

```text
Closes: RU-1
Closes: none, no backlog item
```

## Git attribution

No agent trailers or footers in commits or pull requests.

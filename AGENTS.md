# Agent Guide

This repository is the tutorial "First Athena Query": a Sphinx guide
(`docs/`) plus the small Python files students type in while they follow it.
Merging to `main` publishes the guide to Amazon S3, so be careful.

## Repository Structure

- `docs/`: The tutorial, written in Markdown and built with Sphinx and the
  `sphinx-palewire-theme` theme.
- `athena.py`, `run.py`: The finished code from the tutorial. Students type
  this code by hand, so it must match the lessons.
- `scripts/wrangle_hmda_data.py`: Prepares the sample data the tutorial uses.
- `scripts/`: Also holds the worktree helpers and the suppression check.
- `tests/`: Tests for the helper scripts and agent skills.
- `.github/workflows/`: Documentation build and deploy, plus security checks.

## Rules for this repository

- **Do not change tutorial text, code samples, or the commands the tutorial
  teaches** unless the task asks for it. If a lint or type rule would rewrite
  teaching code, exclude the file in `pyproject.toml` (see `[tool.ruff]` and
  `[tool.ty.src]`) and say so in the pull request.
- `athena.py` and `run.py` are left out of Ruff and ty on purpose, for the
  same reason.
- The `Documentation` workflow deploys to S3 on every push to `main`. Never
  dispatch it or merge to `main` without a person's approval.
- Never commit `.env` files or credentials. `.env.example` lists the
  variables the tutorial uses.

## Development Workflow

```sh
make bootstrap  # Prepare this checkout and install locked dependencies
make check      # Fast, non-mutating lint, format, type and workflow checks
make verify     # Everything CI runs: checks, tests and a strict docs build
make serve      # Preview the tutorial with live reload
```

Use `make fix` or `make format` only when changes to source files are
intended. `make hooks` may also modify files.

If your shell sets `UV_ENV_FILE=.env` but a fresh worktree has no `.env`, the
`make` targets skip it for you. Never create or copy a `.env` just to silence
the error.

### Lint and type suppressions

`make check` includes `make suppression-check`, which compares every
`# noqa` and `# ty: ignore[...]` comment with `scripts/suppression_baseline.json`
and fails when one is new. Never add a suppression just to make a check pass.
Fix the code first. If one is truly needed, name the rule and the reason, and
get a reviewer to agree before you update the baseline with
`uv run python scripts/check_suppression_inventory.py --write-baseline --allow-growth`.

### Agent skills

Skills live in `.github/skills/<name>/SKILL.md`. `make link-skills` (part of
`make bootstrap`) links `.claude/skills` to that folder.

## Worktrees and Parallel Agents

Start new work from the remote copy of `main`. Never branch from local `main`.

```sh
git fetch origin main
git worktree add -b my-branch ../first-athena-query-my-branch origin/main
cd ../first-athena-query-my-branch
make bootstrap
```

- Edit only the current checkout. Give each agent its own worktree.
- Do not run `git stash`, `git reset`, `git clean`, or `git checkout -- .`
  in a checkout another session may be using. Make a temporary WIP commit on
  your own branch instead.
- After a pull request merges, remove its worktree and local branch.
  `make prune-worktrees` lists what is safe to remove.

## Change Guidelines

- Write Google-style docstrings for every function in new code, including
  private ones, with `Args`, `Returns`, `Raises` and an `Examples` section.
- Use short type hints (`list`, `X | None`).
- Build the docs with `make docs-check` after any change under `docs/`.
- Ask a person before publishing, tagging, releasing, or deploying anything.

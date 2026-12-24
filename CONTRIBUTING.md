# Contributing

Clone the repository, move into the directory, and install the dependencies.

```sh
make bootstrap
```

Install pre-commit to run quick automatic checks before each commit.

```sh
uv run pre-commit install
```

Run the fast checks.

```sh
make check
```

Run everything CI runs, including a strict build of the tutorial, before you
open a pull request.

```sh
make verify
```

Preview the tutorial while you edit it with `make serve`.

This is a tutorial that students follow step by step. Keep the code samples
and commands in `docs/` working exactly as written, and keep `athena.py` and
`run.py` in step with them.

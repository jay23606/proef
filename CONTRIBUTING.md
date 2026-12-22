# Contributing to Proef

Thanks for taking a look. Small, focused pull requests are the easiest to review. Issues labelled
[`good first issue`](https://github.com/rbalachandar/proef/labels/good%20first%20issue) are scoped for a first contribution.

## Set up

```sh
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"      # Python 3.10 or newer
```

## Before opening a pull request

Run the checks that CI runs:

```sh
make lint          # ruff
make typecheck     # ty
make test          # fast test tier, in parallel
make test-ci       # the whole suite in CI's minimal "core" environment (no RDKit or NumPy)
```

`make test-ci` matters: a test can pass on a machine with more packages installed and fail in CI's minimal
environment. Tests that need an optional package should skip when it is missing (`pytest.importorskip`).
If `make` is not available (for example on Windows), run `python -m pytest -q` and `ruff check src tests scripts`.

In the pull request, say what you ran and what the result was. CI also runs on every pull request; a first
contribution waits for a maintainer to approve the run.

## Claim an issue first

To avoid two people doing the same work:

- **Comment on the issue before you start** (for example "I'd like to take this"). A maintainer assigns it to you.
- **One open pull request per issue.** If an issue is already assigned, choose another one, or ask in the issue
  whether you can help the assignee.
- **A claim lapses after 14 days** with no linked pull request or update. The issue is then unassigned.
- Typo fixes and other trivial documentation corrections do not need a claim.

If two pull requests do arrive for one unassigned issue, the one that meets the checks first is merged and the
other is closed with thanks.

## Conventions

- **English** for code comments, documentation, issues and pull requests.
- **Conventional commits**: `fix(admet): ...`, `docs: ...`, `feat(cli): ...`, `test: ...`.
- **Simulated data is labelled as simulated** wherever it appears: examples, docs, test fixtures and output.
- **Honest about uncertainty.** A result whose confidence interval straddles the gate abstains. Do not add
  wording or output that makes a result sound more certain than the data supports.
- **Keep the diff focused.** Do not reformat unrelated code or remove unrelated comments in a fix; open a
  separate pull request for that.
- **Add a test** for a bug fix or a new behaviour, and one that would have failed before the change.
- Never commit keys, tokens or personal data. Model keys are read from environment variables only.

## Use of AI tools

AI assistance is welcome here: a large part of this project was written with Claude Code, with tests and CI as
the check. The rules are the same as for any contribution, and the person who submits it is responsible for it.

- **Say so.** If an AI tool wrote a substantial part of the change, mention it in the pull request description.
- **Understand it.** Be able to explain every line and why it is there. A reviewer may ask.
- **Run it.** Run the checks above yourself and report the real result. Do not state that tests passed unless you
  ran them. "Relying on CI" is not a test report.
- **Stay in scope.** Tools often reformat or "improve" unrelated code. Remove those changes before submitting.
- **A person submits it.** A pull request opened and iterated entirely by an automated agent, with no person
  reading the review comments, may be closed.
- **No private data.** Do not paste keys, tokens, unpublished data or personal data into an AI tool or into an
  issue or pull request.

Maintainers may close a pull request that shows no sign of having been checked by its author.

## Areas that get a closer review

Open an issue to discuss the change **before** writing code in these areas:

- safety rules and the safety gate (`src/proef/adapters/bio/safety_rules.json`, `src/proef/core/safety.py`);
- governance (`src/proef/governance.py`) and the verdict logic (`src/proef/core/hypothesis.py`);
- the provenance ledger and its hash chain (`src/proef/adapters/store/`).

These enforce the guarantees the project makes, so changes there are reviewed slowly and carefully.

## Questions and ideas

Use [Discussions](https://github.com/rbalachandar/proef/discussions) for questions and open-ended ideas, and
issues for bugs and concrete tasks.

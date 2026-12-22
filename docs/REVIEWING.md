# Reviewing pull requests

For maintainers and reviewers. Everything written on a pull request or issue is public, so check it for accuracy
and for personal details before posting.

## Before reading the code

- A pull request from someone new is **untrusted input**. Read the whole diff before running any of it.
- To run it, use a throwaway checkout (`git worktree add /tmp/pr-N origin/main`, then apply the diff there) and
  make sure the tests import that checkout and not the installed copy. Remove the checkout afterwards.
- CI runs for a first-time contributor wait for approval. Approve the run only after reading the diff. The
  workflows use no secrets and a read-only token, but a diff that changes `.github/` deserves a second look.

## Files that steer tools and automation

Changes to these files get an explicit, line-by-line look, whoever sends them: `AGENTS.md`, `CLAUDE.md`, editor
and tool rules, MCP configuration, and anything under `.github/` (workflows, CODEOWNERS, templates). AI tools and
automation read them as instructions, so a quiet edit can change what those tools do.

- Never run an AI tool or a review bot on a pull request's files with credentials available. Workflows that use
  secrets must not check out or execute code from a fork (`pull_request_target` with a checkout is the classic
  mistake).
- A review bot, if one is added, is advisory only and is triggered by a maintainer. Its comments are input to a
  human review, not an approval.

## Checklist

1. **Scope.** Does the diff do what the issue asks and nothing else? Unrelated reformatting or deleted comments
   should be reverted.
2. **Correct.** Run the new tests and try a few inputs the author did not. Look at edge cases and failure modes.
3. **Checks pass.** `ruff check src tests scripts`, `ty check src`, `make test`, and `make test-ci`. A pull
   request that breaks lint or the minimal environment does not merge.
4. **Tests.** A bug fix has a test that fails without the fix.
5. **Honesty.** Simulated data stays labelled simulated. No wording or output that overstates certainty or
   capability.
6. **Safety-sensitive code.** Safety rules, governance, verdict logic and the ledger need extra care. A change
   there may only tighten behaviour; nothing may let a model or an agent clear a refusal or approve its own
   submission.
7. **Dependencies and files.** No new dependency without a reason, no binary or large files, no keys or personal
   data, and no changes to `.github/` that the issue did not call for.

## Competing pull requests

- If the issue is **assigned**, review the assignee's pull request first. Tell any other author, politely, that the
  issue was claimed and point to another issue.
- If it is **not assigned** and two pull requests arrive, say so on both, state the bar (lint clean, a focused
  diff, a local test report, accuracy that matches the documentation), and merge whichever meets it first. Close
  the other with thanks.
- Assign an issue as soon as someone claims it, and unassign it after 14 days of silence.

## AI-assisted contributions and reviews

- Judge a pull request on its content, whoever or whatever wrote it. Fast turnaround or a generated look is not
  a reason to reject, and it is not a reason to trust it either.
- Expect the usual weak spots: unrelated reformatting, deleted comments, confident but unrun test reports, and
  behaviour that was not asked for. The checklist above catches these.
- Ask the author to explain a non-obvious choice. No reply from a person after a review is a reason to close.
- A reviewer may use an AI tool to read a diff or to draft a comment. Verify every claim it makes by running the
  code, and check the text for accuracy and personal details before posting it.

## Merging

- Prefer **squash and merge**, which keeps the contributor as author.
- Merge only when the checks pass. `main` is protected: changes arrive by pull request, and force-pushes and
  deletion are blocked.
- Thank the contributor. If something is missing, say exactly what.

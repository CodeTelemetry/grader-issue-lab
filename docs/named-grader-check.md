# A pull request judged by a named Grader

A workspace can hold several Graders. The gate workflow tells CodeTelemetry
which one judges a pull request; with nothing named, the default Grader does.

This pull request targets the branch `grader-check/base`, not `main`, and
carries its own workflow, `.github/workflows/named-grader-check.yml`. That
workflow is the gate workflow CodeTelemetry hands out, changed in three ways:

- It runs on `pull_request`, so GitHub reads the file from this pull request's
  branch. The gate on `main` runs on `pull_request_target`, which GitHub always
  reads from the default branch.
- Its job is named `named-grader-check`, so it is never taken for the required
  check `codetelemetry/validation`.
- The Grader is written in the file. A repository normally sets it through the
  variable `CODETELEMETRY_GRADER`.

`main`, its workflow and the repository's variables are unchanged.

"Passive (reports only)" holds the organization and repository checks and
none of the six task checks. A task check applies when the pull request closes
its issue, and CodeTelemetry takes that list of issues only from the gate on
`main`: a `pull_request` workflow is read from the pull request's own branch,
so the list it sends is not trusted. Asked to judge with task checks and no
trusted list, the gate fails the pull request, which is what the first run
that named this Grader did while it still held them.

No coding session produced this pull request, so there is nothing to score.
What each check shows is whose pass rule decided:

| Check | Grader asked for | Expected |
| --- | --- | --- |
| `named-grader-check` | An id that belongs to no Grader | Fails; the job log names the id |
| `named-grader-check` | "Passive (reports only)", whose rule lets a missing score through | Passes |
| `codetelemetry/validation` (the gate on `main`) | None: the default Grader | Fails: this lab blocks a pull request with no score |

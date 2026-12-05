# A pull request judged by a named Grader

A workspace can hold several Graders. The gate workflow tells CodeTelemetry
which one judges a pull request; with nothing named, the default Grader does.
The check keeps the name `codetelemetry/validation` either way.

This pull request targets the branch `grader-check/base`, not `main`. GitHub
runs a `pull_request_target` workflow from the base branch, so the workflow
file on `grader-check/base` decides which Grader is asked for. The default
branch, its workflow and the repository's variables are unchanged.

No coding session produced this pull request, so there is nothing to score.
What the check shows is which Grader's pass rule decided:

| Workflow on the base branch names | Expected check |
| --- | --- |
| An id that belongs to no Grader | Fails; the job log names the id |
| "Passive (reports only)", whose rule lets a missing score through | Passes |
| Nothing (the default Grader, as on `main`) | Fails: this lab blocks a pull request with no score |

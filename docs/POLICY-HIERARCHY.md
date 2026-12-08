# Policy hierarchy: organization → repository → task

## The rule

```
effective checks = organization ∪ repository(repositoryId) ∪ ⋃ task(issue) for each linked issue
```

* **Organization** checks (`.codetelemetry/org/grader.json`) apply to every repository.
  They carry no `repositoryId`.
* **Repository** checks (`.codetelemetry/grader.json`) carry the recorded
  `repositoryId` (`grader-issue-lab`) and apply only to that repository.
* **Task** checks come only from the approved, versioned mapping
  ([live task checks](../.codetelemetry/tasks.json) or the [offline mapping](../.codetelemetry/demo/task-policy.json), depending on the evaluator). They're selected by the issues that GitHub
  reports the PR closes.

Levels only add. No level can disable, exempt or weaken a check from a broader
level. The offline simulator loader rejects `disable`, `override`, `exempt`, `skip`, `enabled: false`
and any unknown key on a mapping entry. If a check id appears at two levels it
keeps both origins. If the two definitions differ, the policy is rejected rather
than one of them winning.

## Trust boundaries

| Input | Trusted for policy? | Why |
| -- | -- | -- |
| `.codetelemetry/**` on the default branch | yes | reviewed (CODEOWNERS), versioned |
| GitHub closing-issue references for the PR | yes, for *which* issues | read by the service from GitHub, not by the agent |
| PR body, issue body, comments | **no** | anyone who can open a PR can write them |
| Agent output / session text | **no** | the agent is the thing being graded |

The issue only names which mapping entry applies. The mapping decides the checks.
An issue that can't be mapped makes the task level **unknown** while linkage is
required (`requireIssueLinkage: true`). So do missing linkage and linkage from an
untrusted source. Unknown blocks a merge; it is never treated as a pass, and it is
never quietly reduced to just the org and repo checks.

## Verdicts per check (as of the final push)

| Verdict | Meaning |
| -- | -- |
| pass | latest matching run after the final edit succeeded |
| fail | that run failed |
| stale | it only ran before the final edit |
| missing | it never ran, and the evidence is complete enough to say so |
| unknown | deciding output truncated, or a telemetry gap means neither a run nor its absence is provable |

## Recorded workspace policy and offline reproduction

The [policy inventory](../.codetelemetry/README.md) identifies the organization,
repository and issue checks published in workspace policy v3. The public
[PR 11](https://github.com/CodeTelemetry/grader-issue-lab/pull/11) demonstrates
issue 5 selection on November 13, 2026. On head `a73a016`,
[attempt 2](https://github.com/CodeTelemetry/grader-issue-lab/actions/runs/43460790921/attempts/2)
blocked stale evidence. After the checks ran again on the same head,
[attempt 5](https://github.com/CodeTelemetry/grader-issue-lab/actions/runs/43460790921/attempts/5)
passed. The [traceability table](../README.md#traceability) identifies each
staged session and revision.

For offline reproduction, the simulator reads its own
[demo schema](../.codetelemetry/demo/README.md) and the synthetic fixtures in
`examples/evidence/`. See the [reproduction guide](REPRODUCE.md) for commands
and the separate workspace prerequisites for live evaluation.

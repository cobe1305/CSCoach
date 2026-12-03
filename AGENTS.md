# Project working rules

## Read the project baseline

Read `spec.md` before assessing or changing product behavior. Use
`docs/next-step.md` for current work and `docs/FEATURES.md` for documented existing
capabilities. The spec defines the target; existing code and historical roadmap
items do not override it. Follow the user's latest instructions when scope changes.

## Respect the requested kind of work

- Distinguish discussion, assessment, planning and implementation. Discussion or
  agreement on a principle alone does not authorize application code changes.
- During discussion, focus on the current ground rule or decision. Do not keep
  proposing code, redesigns or unrelated milestones.
- For read-only assessment, leave code and saved match data unchanged. Distinguish
  current source behavior, saved historical output and freshly verified behavior.
- When implementation is requested, complete the authorized scope with appropriate
  verification. Do not ask repeatedly for permission already given or invent an
  extra approval step for routine reversible work.
- If a material product choice remains unsettled, ask a focused question while
  continuing independent work that does not depend on the answer.

## Keep scope concrete

Tie product work to requirement IDs in `spec.md`. Prefer small, reviewable changes
addressing an established gap. Do not use assessment findings as authorization for
an overhaul. Do not introduce accounts, hosting, platform apps, a profile system
or a new visual direction merely because they appeared in an earlier backlog.

Preserve unrelated working changes and saved evidence. Do not reset the working
tree or delete local outputs as cleanup. Never include secrets in documentation,
logs or commits.

## Preserve coaching integrity

- Apply the judgment, round-context and evidence rules to all four review areas.
- Separate missing source evidence from extraction or analysis not yet performed.
- Do not turn held utility, damage totals, historical pro usage or match outcome
  alone into a tactical verdict.
- Maintain distinct incidents and transparent counting rules. Corrections must
  propagate to counts, recommendations and summaries.
- Verify current mechanics or meta claims using relevant authoritative sources
  when needed; do not treat dated examples as current verification.
- Do not silently replace missing actual gameplay evidence with diagrams,
  unrelated footage or invented observations.

## Verification and documentation

Use relevant existing tests and add meaningful behavioral coverage for changed
logic. For coaching changes, check real saved match examples and explain what was
actually verified. Inspect presentation when changing how findings or evidence
are shown. Avoid unnecessary full-suite reruns and paid analysis for routine checks.
Respect explicit user constraints on costs and execution.

Keep `spec.md` for agreed requirements and `docs/next-step.md` for gaps, work and
status. Update feature documentation when behavior changes. Report changes,
verification and remaining limitations accurately. Do not mark a requirement met
solely because code was written or a unit test passed.

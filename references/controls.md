# Conditional Controls

## Evidence standard
Use exact logs, source paths, command output, screenshots, issue IDs, vendor docs, or explicit user statements. Separate verified facts, inferences, and unknowns.

## Fresh external research
Use official documentation as the primary source for APIs, SDKs, policies, and platform behavior. Record publication/update date when available. State when information is older than the requested threshold.

## TDD applicability
Use test-first work for deterministic production behavior. Exempt pure copy, exploratory analysis, visual-only design, manual hosting steps, and work where automated tests would not validate the outcome. Substitute targeted validation/manual QA; never fake a test requirement.

## Approval language
Use exact boundaries: "Do not commit, push, deploy, run migrations, execute destructive Git commands, write to external systems, or mutate production data without explicit approval." Remove items that cannot occur in the task.

## Stop conditions
Stop and report for wrong branch; unexpected dirty source; missing required evidence/access; scope expansion; security issue; external documentation contradicting plan; required production mutation; unrelated test failure; unproven root cause.

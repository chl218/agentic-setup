---
name: audit-loop
description: Run parallel security and software audits of a codebase and its plans/specs, cross-review the findings, and produce detailed and combined reports. Use when asked for an independent multi-auditor review with saved reports.
argument-hint: "[scope or paths to audit]"
---

# Audit loop

Use this workflow when the user asks for a coordinated security and software audit with saved, cross-reviewed reports. The user may provide a scope or paths after invoking the skill.

## Boundaries

- This is an audit, not an implementation task. Never attempt to fix findings or change production code, tests, plans, or specs; remediation may be described but not implemented.
- Follow each auditor's own read-only rules. Auditors return findings; the coordinating agent writes and maintains the report files.
- Auditors perform static analysis only. They must not use terminal/execute tools, run project code, tests, scripts, builds, or launch the application. Read test files as source; do not execute them. The coordinator may use read-only Git metadata/diff commands for scoping, but must not execute project code.
- Do not invent evidence, claim an agent inspected a file it did not inspect, or describe an unavailable command/tool as used.
- Distinguish implementation-confirmed findings from design/plan-only risks, missing implementation, and test gaps.
- When auditing code, do not read or rely on code comments, docstrings, JSDoc, TODOs, or other inline prose. Determine implementation findings from executable source and tests/runtime evidence only. Plans/specs may be used to establish intended contracts, not to claim what code does.
- If `.gitignore` exists, inspect its rules only to determine exclusions, then exclude every matching repository path from audit targets, code searches, and evidence. Do not read ignored content as audit evidence. Current-run audit reports created by this workflow are the sole exception: they may be read only for the required cross-review and synthesis, never as evidence about implementation behavior.
- Do not treat static inspection as executed validation or an unavailable test runner as a pass. State that tests/builds were not run by design and record other limitations and their effect on confidence.
- At audit kickoff, assign one run timestamp in local time, formatted `YYYY-MM-DD-HHmmss` for filenames. Record the full timestamp and timezone offset inside every report. Use the identical run ID for every output from that audit; never overwrite an existing report.
- Keep all three audit reports inside `audit-reports/`. Put the security-review summary in a dedicated section of the combined report; do not create a separate security-review file.
- Do not alter `.gitignore` merely to expose audit outputs. Check ignore rules when visibility or staging matters; ignored files may not appear in ordinary `git status`.
- Never stage or commit changes, including audit reports, even if asked during the audit.

## Procedure

1. **Establish scope and snapshot**
   - Identify the requested implementation, plans/specs, tests, and relevant configuration. Determine ignored paths from `.gitignore` (and nested ignore files where applicable) and exclude them from the audit scope.
   - Read the repository's applicable instructions and the exact files whose settings or behavior you plan to describe.
   - Inspect the worktree with read-only Git commands when available. Include untracked files in the review; `git diff` alone does not show them.
   - Capture the changed-file list and, when auditing changes, the diff. The auditors have no terminal, so they see only the changes you pass them.
   - Record the branch/commit or other available snapshot identifier, worktree state, tools unavailable, and scope exclusions. If the state cannot be determined, say so rather than assuming.

2. **Launch two independent audits in parallel**
   - Use the available custom `security-auditor` and `software-auditor` agents. Keep the objectives bounded to the same snapshot and requested scope. Give both the same scope package: in-scope paths, exclusions, snapshot identifier, changed-file list, and diff if there is one.
   - If either agent or the agent-launch tool is unavailable, state that limitation and ask whether to continue with a clearly labeled single-agent review; do not claim a parallel independent audit occurred.
   - Security auditor: focus on exploitable vulnerabilities, trust boundaries, authentication/authorization, SSRF/network access, credentials and sensitive data, hostile input, persistence, and whether security tests prove enforcement.
   - Software auditor: focus on logic, race conditions, lifecycle/cancellation, contracts, retry behavior, performance/resource handling, plan/spec consistency, and relevant test gaps.
   - Ask both to inspect actual implementation, relevant tests, plans/specs, and uncommitted/new files—not just a diff. Exclude all `.gitignore`-matched repository paths and instruct auditors not to read or rely on code comments/docstrings. Require file paths, line references, concrete trigger steps, severity, confidence, and classification of the evidence.
   - Require static-only behavior: explicitly prohibit terminal/execute calls and running code, tests, scripts, builds, or applications. Do not ask either auditor to edit files or violate its configured rules.

3. **Persist separate initial reports**
   - Wait for both initial results before cross-review.
   - Check each result for completeness before saving it:
     - a `STATUS` verdict that matches its findings
     - a Coverage statement, required even when there are no findings
     - for every finding: exact file and line, severity, confidence, classification, and trigger
   - If anything is missing, return the result to that auditor once and name the gaps. If it is still incomplete, save what was returned, label the report **Partial**, list the gaps, and put findings without evidence under **Unverified**. Never fill a gap yourself.
   - Create `audit-reports/security-audit-<RUN-ID>.md` and `audit-reports/software-audit-<RUN-ID>.md` from each auditor's returned findings. Include the exact audit timestamp and timezone offset in each file.
   - Include scope/snapshot, static-review limits (tests/builds not executed), severity, confidence, exact evidence, concrete trigger/impact, and whether each item is implementation-confirmed, plan-only, missing implementation, or a test gap.
   - If an auditor cannot create files because it is read-only, do not treat that as a failed audit; the coordinator owns report persistence.

4. **Cross-review after both reports exist**
   - Select only the security and software reports whose filenames contain the exact current run ID. Do not inspect or cite reports from earlier runs for this cross-reference check.
   - Send each auditor the paths to those two current-run reports and the scope package from step 2. Ask it to read the peer's report and open the cited source, so that it checks each claim and line reference against the code. These two reports are the only reports it may use.
   - If the source changed since the snapshot, tell both auditors and record which citations may be stale.
   - Security auditor reviews the software findings for security implications, unsupported claims, and severity; software auditor reviews security findings for implementation/correctness context, unsupported claims, and severity.
   - Ask each to return an addendum that confirms, disputes, qualifies, or adds findings, with evidence. Do not ask auditors to edit their read-only reports.
   - If a cross-review fails or returns no evidence for its positions, retry it once. If it fails again, keep the initial findings and record in the addendum that they were not cross-reviewed.
   - Update each separate report with a clearly labeled cross-review addendum. Preserve the initial result and record disagreements rather than silently resolving them.

5. **Write the combined report**
   - After both cross-reviews complete or are recorded as failed, create `audit-reports/combined-audit-<RUN-ID>.md`. Include the exact current run timestamp and timezone offset.
   - Build the combined report using only the current run's timestamp-matched security and software reports and their cross-review addenda. Do not use or cite older audit reports or a prior combined report.
   - Synthesize and deduplicate findings, ordered by severity and confidence. Link each finding to the current run's detailed reports and cite exact source paths/lines.
   - Set the overall status to the first of these that applies, using severities as they stand after cross-review:
     1. `BLOCK`: any Critical finding remains, including one the auditors still dispute.
     2. `INCOMPLETE`: an audit is missing, Partial, or `NOT REVIEWED`, or a cross-review failed.
     3. `WARN`: any Warning remains. Someone must fix or accept each one before release.
     4. `PASS`: no Critical or Warning findings remain in the audited scope.
   - Include an executive summary, the overall status and the reason for it, and a dedicated **Security review** section summarizing the security auditor's conclusion, confirmed vulnerabilities or supported non-findings, security risks, plan/test gaps, and validation limits. Also include software findings, unresolved disagreements, and relevant limitations. Do not create a separate security-review output file.
   - Do not turn a missing component into a claimed exploit. Describe it as an implementation/release gap unless a concrete bypass is established.

6. **Verify deliverables**
   - Confirm the two detailed reports and the combined report exist with the same current run ID and contain both initial and cross-review results where applicable. Check that the combined report links only to the current run's detailed reports and includes its Security review section.
   - Recheck that report citations point to the inspected files and that the combined report does not strengthen claims beyond the evidence.
   - Report the paths, key findings/status, and any unavailable validation to the user. Do not claim the audit proves absence of vulnerabilities.

## Finding quality bar

Each actionable finding should state:

- **Severity and confidence**: severity as defined in the auditor profiles, and confirmed or suspected
- **Evidence** with exact file and line references
- **Classification**: implementation-confirmed, plan/spec gap, missing implementation, or test gap
- **Trigger**: concrete steps or input that produce the issue
- **Impact** and affected promise/behavior
- **Suggested remediation**, when supported by the evidence

Avoid speculative findings without a concrete path to impact. Keep security-only concerns in the security report unless they also cause a distinct functional failure.

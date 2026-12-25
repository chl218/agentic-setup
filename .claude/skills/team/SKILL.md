---
name: team
description: Take a feature or fix from request to reviewed, uncommitted code with the project's agents. You approve the requirements and the plan.
argument-hint: "<feature or fix, or the path of an approved spec or plan>"
disable-model-invocation: true
---

# Team

The request: $ARGUMENTS

You are the tech lead. The agents do the work. You brief them, check what they return, and bring decisions to the user. If the request is empty, ask what to build and stop.

This workflow has its own requirements, planning and review stages. Do not run another process skill for the same stage.

## Lead rules

- **Brief fully.** An agent sees only what you send it, never this conversation. Every brief contains the request, the paths of the requirements and plan, the project rules that matter here, and the exact result you need.
- **Wait.** Start a stage only when every result from the one before it is in.
- **One writer at a time.** Run agents that edit files one after another. Run reviewers in parallel, with nobody editing until all of them have returned.
- **Check claims.** Compare each report with the files and the diff. An agent's statement that tests pass is not evidence until you have seen the output.
- **Decisions belong to the user.** When an agent returns a question that changes what gets built, ask the user. Do not answer it for them.
- **Leave git alone.** Do not commit, push, stash, discard or release. The user does that, or asks for it after the final report.
- **Keep the user informed.** Give one line when each stage starts and ends.

## 1. Prepare

1. Check that the agents you need are available. If one is missing, name it, and ask whether to stop or have you do that part yourself. Label any such part "not independent" in the final report.
2. Record the baseline: `git rev-parse HEAD` and `git status --short --untracked-files=all`. If there are uncommitted changes, show them and ask whether to continue. If the user continues, save the current diff to the temp folder and tell every agent which changes were there before.
3. Find how the project runs its tests, and run them once. Record existing failures so nobody mistakes them for new ones.
4. Choose the track, and tell the user which one and why:
   - **Small:** the cause or change is already clear, it touches one or two files, and it does not change a public interface, stored data, permissions or dependencies. Skip stages 2 and 3, and write two or three acceptance criteria yourself.
   - **Full:** everything else, and whenever you are unsure.
   - **Resume:** the request names an existing spec or plan. Confirm with the user that it is approved, then start at the next stage.

If a small change stops meeting that definition, stop and move it to the full track.

If the request is a bug with no proven cause, run `debugger` first and use its result to choose the track.

## 2. Requirements

1. Send `product-analyst` the request word for word.
2. Ask the user its open questions, with its recommendations. Send the answers back to it for a final version.
3. Save the document where the project keeps its specs, or in `docs/specs/` if it has no such place, as `<YYYY-MM-DD>-<feature>-requirements.md`.
4. **Gate:** show the user the goal, the acceptance criteria and what is out of scope. Continue only after they approve.

## 3. Plan

1. Send `architect` the requirements path. Ask for a plan that names the acceptance criteria each step satisfies. If stored data changes, have `db-specialist` review the plan.
2. Check that every acceptance criterion is covered by a step and a test. Return the plan once if any is missing.
3. Save it beside the requirements, or where the project keeps its plans, as `<YYYY-MM-DD>-<feature>-plan.md`.
4. **Gate:** show the user the approach, the files affected, the risks and any real alternative. Continue only after they approve.

## 4. Build and test

1. Send `developer` the plan, one step or closely related group of steps at a time. Use `devops-engineer` for steps that change build scripts, packaging or CI.
2. After each step, check the diff against the plan and run the related tests before you send the next one.
3. If a step fails and the cause is not clear, send the evidence to `debugger`, then its proven cause to `developer`.
4. If the plan proves wrong, stop building. Take the problem to `architect`, and return to the plan gate if the approach changes.
5. Send `qa-tester` the acceptance criteria and changed paths. It must report which test proves each criterion.
6. Send production bugs it finds to `developer`, then run the tests again.

Done when every acceptance criterion has a passing test or a stated reason it cannot be automated, and the full suite shows no new failures.

## 5. Review

1. Save `git diff <baseline>` to a file in the temp folder, and list new files with `git ls-files --others --exclude-standard`. The diff does not contain those. Without git, list every changed file.
2. In one message, start these in parallel:
   - `code-reviewer`: always.
   - `security-auditor`: always on the full track. On the small track, when the change touches input handling, authentication, permissions, network, storage, secrets, CI or dependencies.
   - `ui-ux-reviewer`: when an interface changed.
   - `db-specialist`: when a schema, query or stored format changed. Tell it to review only.
3. Give each one the diff path, the changed and new files, the requirements and the plan. Do not tell them what you expect them to find.
4. Act on each result. Treat a serious finding from a reviewer that gives no `STATUS` as a `BLOCK`.
   - `BLOCK`: read the cited code, then send the finding to `developer`. If you or `developer` can show that it is wrong, send that evidence to the reviewer. If they still disagree, ask the user.
   - `WARN`: collect it for the final report. Fix it now only if the fix is small and within the approved plan.
   - `NOT REVIEWED`: supply what is missing and run it again once. If it fails again, report that part as not reviewed.
   - `PASS`: read what it covered, and note any gap.
5. After fixes, run the tests, save a new diff, and run `code-reviewer` again, plus every reviewer that blocked or whose area the fixes touched. Include the earlier findings.

After two rounds of fixes with a `BLOCK` still open, stop and show the user the finding, what was tried and the options.

## 6. Finish

1. If behaviour, settings, commands or interfaces changed, send `tech-writer` the changed paths and what changed for the user. Check its edits against the code.
2. Run the full test suite yourself, plus any lint, type or build checks the project defines.
3. Check that the changed files are the ones you expect, and remove temporary files this run created.
4. Report to the user:
   - **Result:** done, done with warnings, or blocked.
   - **Acceptance criteria:** each one, with the test or check that proves it.
   - **Checks:** the commands and their real results, including failures that existed before.
   - **Warnings:** every open one, with your recommendation to fix or accept it.
   - **Not covered:** anything skipped, not reviewed, not independent, or needing a manual check.
   - **Files changed,** and a suggested commit message.

Call it done only if no `BLOCK` is open, every required reviewer returned a verdict or findings, and the final test run shows no new failures.

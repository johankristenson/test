# Project instructions

Read the README, project plan and task before making changes. Check the repository and branch. Develop product features in the derived project. Changes to the template itself should improve the shared workflow.

## Language and scope

Use English for file and directory names, including requirement filenames. Requirements and acceptance criteria may be written in any language. Preserve stakeholder wording, examples and quoted product text. Add a clearly labeled translation only when useful. Keep the stable source ID and choose a descriptive English filename even when the issue title is in another language.

Use the smallest coherent change that meets the user's goal. Check assumptions against the code and its callers. Ask when different interpretations would materially change the result. Distinguish observed results from assumptions and outstanding checks.

## Project plan and requirements

Start with [PROJECT_PLAN.md](PROJECT_PLAN.md). Agree on the source list and scope with the requirements owner. Import one file per issue into `requirements/todo/` using the [template](requirements/TEMPLATE.md). Match by source system, project and issue ID across both status directories. Keep the filename stable when the title or status changes.

Reconcile the list at planning and reporting time. Check the source issue before starting work and before marking it complete. Update source requirements and acceptance criteria while preserving implementation notes and verification evidence. If access fails, report the last successful sync. Investigate removed issues and issues closed without delivery. Record withdrawn or superseded requirements separately in the plan. After confirmation, archive a withdrawn file by removing it in a traceable commit.

Check off verified criteria. Once all are met and the solution is on the default branch, record the full Git commit hashes that together resolved the issue. Explain which change and criteria each covers. Inspect each diff and verify ancestry, for example with `git show <hash>` and `git merge-base --is-ancestor <hash> origin/main` after fetching origin. Substitute the actual remote and branch.

Use the final squash or rebased hashes and include relevant commits across PRs. Once the final hashes are known, move the file to `requirements/done/` in a follow-up documentation change, keeping its name. If evidence is missing, keep it in todo and note the gap. Count delivery once the move is on the default branch. For reopened requirements, move the same file back to todo and reopen affected criteria. At milestones and on request, calculate progress from requirement files on the default branch and state scope and date.

## Dependencies

Read the intended use and release decisions in README and the [dependency and licensing guide](agent-instructions/dependencies-and-licensing.md). Ask the requirements owner when an unresolved decision affects suitability. Pending clarification, use an approved component within its approved scope, the standard library or a mock, and continue independent work.

## Working with other agents

1. Record the outcome and observable acceptance criteria in the issue. Assign owners, branches, files and dependencies for each subtask. Read related open PRs first.
2. Use one branch and worktree per subtask. Coordinate ownership and merge order before editing shared code.
3. Agree on interface examples covering input, output and failure. Notify dependent agents when the contract changes.
4. Link each PR to the requirement. Describe changes, checks actually run, open questions, dependencies and review order.
5. Give another agent the [review instructions](agent-instructions/code-review.md). Record the reviewed commit, findings and remaining checks. Identify the reviewer session or role when agents share an account. Disclose if no separate reviewer was available.
6. Resolve findings or explain the decision. Have the reviewer inspect the changed diff. After a dependency merges, update the branch and test the combined behavior before the next merge.

## Documentation, tests and tools

Create `docs/` in a derived project when lasting documentation is needed. Link guides and decisions from README. Keep shared agent rules here. Put purpose and usage at the top of source files where helpful. Use inline comments sparingly to explain important constraints, decisions or surprising behavior.

Use synthetic data and mock endpoints for parallel development and difficult error cases. Base mocks on the agreed contract and report separately what ran against the real implementation. Keep checked-in tests focused on important behavior, shared contracts and specific regressions. Reuse existing cases where possible and keep one-off debugging scripts local.

Give tests and tools descriptive English filenames, such as `test_order_search_shows_not_found_for_unknown_order_number.py` or `start_mock_order_api_for_local_client_testing.py`. Prefer the longer name when it clarifies purpose. Put the invocation and purpose on the first line of a tool script, directly below any required shebang or technical header:

```python
#!/usr/bin/env python3
# Run: python3 tools/start_mock_order_api_for_local_client_testing.py — starts the local order API for client testing.
```

Use the verification commands in README. Exercise the normal entry point and reproduce a bug before checking its fix when possible. Report commands, results and any unavailable checks in the PR. Keep secrets and production data out of examples, logs and code. Check merge triggers and follow the project owner's merge and deployment decisions. Leave the PR open if authority is unclear.

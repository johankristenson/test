# Code review assignment

Give the reviewer the requirement, PR, dependent PRs, target branch and exact commit.

1. Read the original requirement. Identify what the user or calling service should observe.
2. Review the diff against the target and trace affected callers. Check the acceptance criteria, a relevant failure case and shared assumptions at interface boundaries.
3. Run relevant README checks. For work spanning PRs, inspect the combined change and exercise it together. Record versions and mocked dependencies. Check that committed tests have lasting value, filenames explain purpose and tool scripts state invocation and purpose at the top. Check that new project documentation is discoverable from README.
4. Report concrete findings with file, circumstances, expected behavior and actual behavior. Distinguish reproduced failures from risks found by inspection. List checks blocked by missing environments or dependencies.
5. Post the review on the PR with reviewed commit, checks and required fixes. Verify fixes against the new commit.

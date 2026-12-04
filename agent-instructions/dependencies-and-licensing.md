# Selecting and maintaining dependencies

1. Identify the capability needed. Check whether the standard library or an existing component covers it. Justify a new package in terms of functionality, maintenance, compatibility and additional dependencies.
2. Identify the exact version and intended use. Distinguish development tools, build dependencies and shipped code. Inspect what the build includes in the deliverable.
3. Read the license files and exceptions for that version. Check new transitive dependencies. Record the license, preferably as an SPDX expression, and link to the evidence. Document conflicting information.
4. Compare the terms with the intended use, distribution model, project license and customer requirements. Check applicable obligations such as notices, license texts, source availability or network-use conditions. For dual or commercial licensing, record which option the project can use and why.
5. Use the project's package manager, update manifests and applicable lockfiles together, and run relevant tests. Review changes in dependencies and terms on upgrade. Verify that required notices and other obligations are addressed in the release.

## When information is missing

Ask the requirements owner a concrete question, for example whether the team will operate the service or customers will receive a container. Ask which terms have been approved for that delivery. Repository visibility alone cannot establish intended use.

If the owner is unavailable, record the open decision and defer additions or upgrades whose terms or permitted uses are unclear. Continue with approved code, the standard library or a mock interface where possible. Leave the choice of project license to the owner.

## Record the decision

Include package, version, use, license source, assessment and required actions in the PR. Document lasting license choices, exceptions and release obligations in the derived project's documentation. Reassess affected dependencies if an internal prototype becomes a customer distribution.

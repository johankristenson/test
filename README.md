# A project template for agentic programming

Use this template to give each new project its own repository and a shared way of working with coding agents. The [agent instructions](AGENTS.md) describe how to split work, agree on interfaces, review each other's changes and test the combined result.

## Start a project

Choose **Use this template → Create a new repository** on GitHub, then clone the new project. Check its remote with `git remote -v`. In the first pull request, describe the product, its local setup, working test commands and who may merge or deploy. Fill in the [project plan](PROJECT_PLAN.md) with the requirements owner.

Use English file and directory names. Requirements, acceptance criteria and examples supplied by stakeholders may be written in any language. Preserve their meaning and original wording when importing them.

## Connect a coding agent

Keep shared rules in `AGENTS.md`. Codex reads this file. `CLAUDE.md` and `GEMINI.md` import it for Claude Code and Gemini CLI. The Copilot instructions under `.github/` ask Copilot to open it. Automatic loading depends on the client, its settings and repository access.

For other tools, give each session this starting instruction:

> Read and follow AGENTS.md at the repository root. Read README.md for project context, the requirement file for acceptance criteria and the linked guides that apply to the task. Identify any required file you cannot access.

Attach the files for a chat without repository access. In an API integration, have the client read and supply their contents.

## Intended use and release

| Decision for the requirements owner | Project answer |
| --- | --- |
| Who will use the software and for what purpose? | Open |
| How will it be delivered, for example internally, as SaaS, a customer installation, an SDK or published source? | Open |
| What project license, customer agreements and commercial or closed-source requirements apply? | Open |
| Which dependency terms are acceptable, and who decides uncertain cases? | Open |

Update these answers when use or distribution changes. Follow the [dependency and licensing guide](agent-instructions/dependencies-and-licensing.md) for additions, upgrades and changes of use.

## Where information belongs

This README is the template's main guide. Detailed instructions for agents live in `agent-instructions/`. In a project created from the template:

- Use [PROJECT_PLAN.md](PROJECT_PLAN.md) for scope, milestones, priorities and progress.
- Import one issue per Markdown file using the [requirement template](requirements/TEMPLATE.md). Keep open, active and blocked issues in `requirements/todo/`. Once verified on the default branch, record the commits that resolved the issue and move the file to `requirements/done/` under its original name.
- Use the project's README for product purpose, quick start and links. Create `docs/` only in a derived project when it needs lasting documentation such as an API contract, architectural decision or operating guide. Update the guide alongside the implementation and link back to the issue where useful.

## Work in parallel

For two agents on the same machine, open one worktree per branch. For example, from a project with an origin remote and a main branch:

```sh
git fetch origin
git worktree add -b feature/api ../project-api origin/main
git worktree add -b feature/client ../project-client origin/main
```

Suppose an issue calls for order lookup by number. Its acceptance criteria cover displaying the status of an existing order and displaying “Order not found” for an unknown number. Agree on the interface in the issue:

| Owner and branch | Agreed behavior |
| --- | --- |
| Agent A, feature/api | GET /orders/42 returns HTTP 200 and {"id":42,"status":"shipped"} for the example order. An unknown order returns 404. |
| Agent B, feature/client | Display the status on 200 and the specified message on 404. Use mock responses while the API is under development. |

Both agents link their PRs to the issue. B reviews the API responses; A reviews the client's handling of each response. Give each the [review instructions](agent-instructions/code-review.md). Combine the changes on a temporary integration branch and run both cases with the real API and test data. Record the commits tested, observed results and remaining work so another session can pick up the issue.

## Origins and inspiration

This template draws on our experience developing software with AI agents, including using mock endpoints, choosing which tests to keep and naming tools for the next person who will run them. [CCPM](https://github.com/automazeio/ccpm) inspired coordination through GitHub Issues and separate Git worktrees. [Superpowers](https://github.com/obra/superpowers) inspired review against the original requirement and review of the integrated change.

The instructions, templates and order example were written for this repository. No code or documentation was copied from those projects. If material is later copied or adapted, identify the affected files, source version and modifications here and include the notices required by the source license.

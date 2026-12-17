# Repository agent guidance

Read [README.md](./README.md) for this repository's purpose and existing development procedures. These rules govern contributions to ctx itself; they do not change generated project templates or demo fixtures.

## Required independent review

Authorized maintainers must read the independent review policy in `overlord/docs/technical/AGENT_WORKFLOW.md` on its current main branch. Apply its review requirements and reviewer selection alongside local checks. Leave review pending if the policy is unavailable.

## Existing work and approval boundaries

Use an isolated branch/worktree and PR; preserve unrelated work. Run the checks appropriate to the changed files and satisfy required CI. The review requirement does not replace stronger existing validation or repository-specific push approvals. Never push directly to the default branch. Only Don merges; production changes, deployments and PC operations require his explicit approval. Exclude credentials and environment files from review materials. Use full descriptions in founder-facing text.

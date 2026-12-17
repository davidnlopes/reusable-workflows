# Quality gates

Every gate blocks.

## Deterministic gates

`task quality:gates` runs every deterministic gate, and the Quality Gate workflow runs it on every pull request.

| Name | Command | Purpose |
| --- | --- | --- |
| YAML and workflows | `task lint:yaml lint:actions` | Every tracked YAML file, the composite action included, passes `yamllint --strict`, and every workflow passes `actionlint`. |

## Judgment gates

| Name | Description | Purpose |
| --- | --- | --- |
| Commit type | The pull request title is a Conventional Commit whose type and scope match the change, and a change that breaks callers, such as a removed or renamed input, secret, output or workflow, is marked as breaking. | The squash merge makes the title the commit, semantic-release derives the version from it, and callers pinned to a major version receive every release of it. |
| Pinned actions | Every action a workflow or the composite action uses is pinned to a full commit SHA, followed by a comment naming its version. | Callers run these workflows with their own permissions and secrets, and Renovate reads the version comment to update the pin. |
| Caller documentation | A change to the set of workflows, their inputs, secrets or required permissions updates the workflow table and examples in `README.md`. | Callers learn how to use a workflow from the README. |

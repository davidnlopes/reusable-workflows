# Quality gates

Quality gates encode what a correct change on this project looks like. Run the deterministic gates locally before opening a pull request, and use your own judgment to assess the judgment gates (if they exist).

## Deterministic gates

| Name | Command | Purpose |
| --- | --- | --- |
| YAML and workflows | `task lint:yaml lint:actions` | Every tracked YAML file, the composite action included, passes `yamllint --strict`, and every workflow passes `actionlint`. |
| Comments | `task lint:ast-grep` and `task lint:ast-grep-test` | No YAML or HCL file keeps a comment written for people, only comments a tool reads, and the rules' own tests pass. |

## Changing the quality gates

* Never change this document without the user explicit approval.
* You can propose changes to this document (add, edit or remove gates), by showing the user the specific edits you want to make for his approval.
* When a deterministic gate changes, make sure `quality:gates` task on `Taskfile.yml` is updated accordingly.

# Quality gates

## Deterministic gates

| Name | Command | Purpose |
| --- | --- | --- |
| YAML and workflows | `task lint:yaml lint:actions` | Every tracked YAML file, the composite action included, passes `yamllint --strict`, and every workflow passes `actionlint`. |

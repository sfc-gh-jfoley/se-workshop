# se-workshop

Cortex Code CLI plugin for SE customer workshop delivery.

## Install

```bash
cortex plugin install https://gitlab.com/joey.foley/se-workshop.git
```

## Skills

| Skill | Use When |
|---|---|
| `se-workshop:se-lab-intake` | Starting workshop planning for a customer |
| `se-workshop:executive-account-planning-markdown` | Researching an account before engagement |
| `se-workshop:snowflake-ml-container-runtime` | Building ML/Container Runtime lab modules |

## Workflow

```
se-lab-intake (discovery → intake doc)
  └── feeds lab-builder (bundled skill) via Intake Document Fast Path
```

## Prerequisites

See [PREREQUISITES.md](./PREREQUISITES.md).

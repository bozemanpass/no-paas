# no-paas

A [Claude Code plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces)
of agent skills for deploying software on plain VMs and clusters you control — no PaaS
required.

The product skills are mastered in the repositories they document; this repo is a
catalog pointing at them, plus one plugin of its own: the toolchain journeys, which
belong to the toolchain rather than to any single tool.

## Installation

```
/plugin marketplace add bozemanpass/no-paas
/plugin install bpi-stack@no-paas
/plugin install stirlingbridge-machine@no-paas
/plugin install machine-provisioning@no-paas
/plugin install no-paas-toolchain@no-paas
```

## Plugins

| Plugin | Source | What it does |
| --- | --- | --- |
| `bpi-stack` | [bozemanpass/stack](https://github.com/bozemanpass/stack) | Package multi-container systems as BPI stacks; deploy to Docker Compose or Kubernetes. |
| `stirlingbridge-machine` | [stirlingbridge/machine](https://github.com/stirlingbridge/machine) | Create and manage cloud VMs on DigitalOcean, Vultr, and Google Cloud Platform. |
| `machine-provisioning` | [stirlingbridge/machine-provisioning](https://github.com/stirlingbridge/machine-provisioning) | Provisioning scripts turning a fresh VM into a Docker host or single-node k8s cluster. |
| `no-paas-toolchain` | [this repo](plugins/toolchain) | The end-to-end journeys: sequencing, artifact handoffs, and checkpoints across all three tools. |

The external entries assume the named repos carry a `skills/` directory (and
optionally a `.claude-plugin/plugin.json`); install fails gracefully until they do.

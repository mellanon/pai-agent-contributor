# PaiContributor

A community PAI agent that helps contributors navigate the PAI ecosystem.

## Install

```bash
pai-pkg install git@github.com:mellanon/pai-agent-contributor.git
```

After install, the agent is available as a subagent type:

```
Agent(subagent_type="PaiContributor", prompt="How do I publish a skill?")
```

## What it knows

- pai-pkg: install flow, manifests, trust tiers, multi-source registry
- pai-collab: SOPs, trust model, REGISTRY.yaml, publishing pipeline
- Artifact types: skills, tools, agents, prompts

## Structure

```
pai-agent-contributor/
  pai-manifest.yaml    # Capability declarations
  agent/
    PaiContributor.md  # Agent personality and knowledge
```

## License

MIT

# Agent Control Plane

A drop-in AWS platform for running MCP servers and AI coding agents, with company login, no credentials
exposed to agents, and NIST SP 800-53 evidence built in.

> **Status:** planning. Nothing here is deployable yet. See [`docs/PROJECTS.md`](docs/PROJECTS.md).

## The problem
Teams connect AI agents to real systems with personal API keys, no inventory of tools, weak audit trails, and
nothing to show an assessor. When something goes wrong, it is hard to say what would have stopped the agent.

## The plan
- **Identity:** developers sign in with company login, and every action traces to a person and an agent.
- **MCP gateway:** one approved entry point that controls who can use which tools.
- **Credential broker:** vendor credentials stay on the server side, never with the agent.
- **Agent sandbox:** agents can reach only approved destinations.
- **Evidence kit:** break-out tests and configuration checks that produce evidence for each control.

The gateway, broker, and login are planned on top of the open-source
[MCP Gateway & Registry](https://github.com/agentic-community/mcp-gateway-registry), pending a gap assessment.
This project adds the hardened AWS deployment, the sandbox, and the evidence.

## What it does not do
Using this will not make a system compliant. It is designed to demonstrate the controls it implements and to
state which ones belong to AWS or to you. It has no authorization to operate. Use synthetic or low-risk data only.

## Docs
- [`docs/PROJECTS.md`](docs/PROJECTS.md): scope, project order, and acceptance checks
- [`docs/DECISIONS.md`](docs/DECISIONS.md): decision log
- [`docs/references/`](docs/references/): prior art and guidance

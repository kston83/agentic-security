# Decision log

| Date | Decision | Reason | Status |
| - | - | - | - |
| 2026-10-01 | Separate project from CUI Navigator | Different product; CUI Navigator stays as-is | Decided |
| 2026-10-01 | Emulate AWS with Floci, not LocalStack | Free and open source; LocalStack community edition sunset in March 2026 | Superseded 2026-12-23 |
| 2026-10-01 | Build on Roblox's published broker + gateway design; add Agent Gate and MCP Vet | Credible prior art; their paper names the two gaps | Superseded 2026-12-23 |
| 2026-10-01 | Synthetic data only | Demo runs outside any authorized boundary; Jev provider FedRAMP status unverified | Decided |
| 2026-10-01 | TypeScript for all services | Matches `@typesafe-ai/sdk` and the MCP TypeScript SDK | Superseded 2026-12-23 |
| 2026-10-01 | OpenTofu for IaC | Open license; Terraform-compatible | Proposed |
| 2026-10-01 | Scripted agent for evals; Claude Code as the agent in demos | Repeatable evals and a realistic demo | Proposed |
| 2026-10-01 | Apache-2.0 license | Common, permissive, federal-friendly; matches the upstream registry | Proposed |
| 2026-10-01 | Project name `agent-control-plane` | The GitHub repo is already public as `agentic-security`; pick one | Proposed |
| 2026-12-23 | **Pivot:** one drop-in AWS platform for MCP servers and coding agents that produces its own 800-53 evidence | The Roblox pattern is now largely available as open source; hardening and evidence on AWS are the gap we found | Decided |
| 2026-12-23 | First user is a team of developers using coding agents, with low-risk, non-sensitive data | It is the problem Roblox described; the joint agentic AI guide advises low-risk, non-sensitive tasks | Decided |
| 2026-12-23 | Defaults: ECS, commercial AWS with GovCloud-ready code, any standard OIDC provider | Owner chose the defaults | Decided |
| 2026-12-23 | Build on MCP Gateway & Registry instead of writing a gateway | Apache-2.0, active, deploys to ECS and EKS, documents per-user credential storage and injection | Proposed, pending P1 |
| 2026-12-23 | Security decisions are enforced by deterministic controls; Jev, Agent Gate, and CUI guard are parked | The guide says to enforce boundaries in infrastructure, not by model judgment alone; avoids sending data to a third party | Decided |
| 2026-12-23 | Final evidence comes from a real AWS account; Floci is optional for quick tests | An emulator can't show that AWS enforces a control | Decided |
| 2026-12-23 | Fixes the upstream registry would want go upstream | Avoids maintaining a fork | Proposed |
| 2026-12-23 | Python for the evidence kit | The upstream registry is Python; the reason for TypeScript was the Jev SDK, now parked | Proposed |
| 2026-12-23 | The enforced agent sandbox runs in AWS; the local one is for testing | A developer can change a sandbox on their own laptop | Proposed |
| 2026-12-23 | Work-specific settings, account details, and data stay out of this public repo | Employer confidentiality; the owner should also confirm their employer's open-source and code-ownership rules | Proposed |

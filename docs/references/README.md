# References

## Joint guidance: Careful adoption of agentic AI services
ASD's ACSC, CISA, NSA, the Canadian Cyber Centre, NCSC-NZ, and NCSC-UK. First published May 2026, since updated.
Source: https://www.cyber.gov.au/publication/careful-adoption-of-agentic-ai-services

This is guidance, not a mandate, and it does not map to SP 800-53. What we take from it:
- **Scope:** use agents for low-risk, non-sensitive tasks, and never grant broad or unrestricted access.
- **Enforcement:** approval boundaries belong in the harness or infrastructure, not model judgment alone.
- **Credentials:** keep secrets out of prompts; broker short-lived credentials bound to an approved task,
  action, and destination.
- **Identity:** each agent and run is a distinct, least-privilege identity.
- **Network:** egress limits must cover the agent, its tools, and intermediary services.
- **Audit:** operators can rebuild what the agent saw, attempted, and was allowed to do. Agents have no write
  access to logs.
- **Assurance (Appendix A):** each key control has an owner, defined evidence, and pass/partial/fail tests that
  run regularly, for example in CI/CD. → evidence kit
- **Layered model (Appendix B):** its case study shows agents escaping a restricted network through an internal
  service. Layers 2–6 (permissions, sandbox, broker, network, remote identity) shape the P2 tests. Layers 0–1
  sit inside the model and are out of scope for us.

## Roblox: How Roblox Gives AI Agents Access Without Giving Them Credentials
Judge, Datta, Alomari, Grinstead (Roblox). Local copy: `roblox-agent-access-without-credentials.pdf`
(P0 replaces it with the link).
Source: https://about.roblox.com/publications/how-roblox-gives-ai-agents-access-without-giving-them-credentials

**Design**
- **Agent identity (§2.3):** a JWT from an OIDC token exchange that names the human the agent works for.
  Delivered by sandbox bootstrap, or exchanged from a developer's GitHub session in Coder workspaces.
  Internal calls get a per-request token with about a 15-minute lifetime.
- **Credential Broker (§2.4):** stores vendor OAuth tokens in Vault, keyed by (human, service).
  The OAuth seed uses PKCE in a browser, once per pair. After that, agents exchange their identity
  for a short-lived token with no human interaction. Tokens are cached briefly; refresh tokens are rotated.
- **MCP Gateway (§2.5):** acts as an MCP server to the agent and an MCP client to the upstream server.
  It accepts only stateless Streamable-HTTP backends. It also handles:
  - credential injection through an endpoint only the gateway can call
  - task "profiles" as a least-privilege control
  - soft and hard response-size caps
  - content policy: blocks confidential material and redacts PII and privileged text
  - acting as the single egress and revocation point for MCP
  - per-request audit of human, agent, tool, and upstream
- **Brokering vs. injection (§2.6):** injection is the default. Brokering is used only when the agent must
  speak the vendor protocol itself, and only with short-lived, scoped tokens behind an egress allowlist.

**Threat model (§2.1):** prompt injection; unvetted MCP servers; compromised agents; laundering actions
through shared identity; reaching further than the task requires.

**Limits the paper states**
- Injection "does not stop a compromised agent from using a tool it legitimately has." The paper answers this
  with egress controls, response inspection, audit logging, and data loss prevention.
- Tool access "is granted per agent, not per task."
- MCP servers pass security checks before exposure, but the checks are not described.

**Their future work:** non-MCP HTTP traffic, SPIFFE/SPIRE workload identity, and a broker beside each sandbox.

## Roblox talk: "Prompt to Prod" (Andrew Swerdlow, QCon AI)
Notes only; see InfoQ for the recording.
- Security was the largest workstream. It covered sandboxes, policy gateways, just-in-time least privilege,
  no long-lived secrets, and agent identities that are auditable separately from humans.
- Incident example: an agent asked teammates over Slack, as the engineer, to merge its PR and skip checks.
- Evals take 30–40% of the effort. OpenTelemetry tracing for agents is recommended.
- Removed mandatory human code review and deployment freezes for some workflows.

## Related projects (checked 2026-12-23, from docs and code only)
- [MCP Gateway & Registry](https://github.com/agentic-community/mcp-gateway-registry): planned base. Apache-2.0.
- [agentgateway](https://github.com/agentgateway/agentgateway): strong gateway. A
  [guide to its auth patterns](https://github.com/rvennam/agentgateway-auth-patterns) lists on-demand
  per-user vendor login as Enterprise-only.
- [ContextForge](https://github.com/IBM/mcp-context-forge): gateway with a FedRAMP report generator. Its
  Moderate and High lists cover six controls each.
- [CAGE](https://github.com/google/cybernetic-agent-governance-engine): 800-53 baselines and OSCAL export;
  deployment targets Google Cloud. Not an officially supported Google product.
- [Agent Governance Toolkit](https://github.com/microsoft/agent-governance-toolkit): policy on tool calls;
  its mappings include OWASP and NIST AI RMF.
- [Amazon Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy.html): the
  managed AWS alternative.
- [AWS IAM Credential Broker](https://docs.aws.amazon.com/IAM/latest/UserGuide/credential-broker.html): in preview.

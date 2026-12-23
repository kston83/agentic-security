# Projects

## What we are building
**A drop-in AWS platform for running MCP servers and AI coding agents, with company login, no credentials
exposed to agents, and NIST SP 800-53 evidence built in.**

**Problem.** Teams connect agents to real systems with personal API keys, no inventory of tools, weak audit
trails, and nothing to show an assessor. Gateways, brokers, and sandboxes exist. What is hard to answer is:
"If this agent goes rogue, what stops it, and can you prove it?"

**First user.** A team whose developers use coding agents (such as Claude Code) and need them to reach
internal and SaaS tools through MCP. Low-risk, non-sensitive data only.

**What a customer supplies:** an AWS account and network, a domain, an OIDC login provider, and a list of
approved tools.

**What this is not:** an authorized system, or a product that makes anyone compliant. It demonstrates the
controls it implements. The customer owns the rest and the overall authorization.

## Components

| Component | Purpose | Source |
|---|---|---|
| Identity | Company login; every action traces to a person and an agent | Upstream registry + our config |
| MCP gateway | One approved entry point; controls who can use which tools | Upstream registry |
| Credential broker | Vendor credentials stay on the server side | Upstream registry |
| Hardened AWS deployment | Restricted network, customer-managed keys, protected logs | **We build** |
| Agent sandbox | Agents reach only the gateway and approved destinations | **We build** |
| Evidence kit | Break-out tests, configuration checks, control matrix, reports | **We build** |
| MCP hosting pattern | Standard locked-down way to run your own MCP servers | **We build** (Release 2) |

"Upstream registry" is [MCP Gateway & Registry](https://github.com/agentic-community/mcp-gateway-registry)
(Apache-2.0). P1 decides whether it is good enough to build on.

## Evidence model
Each control is backed by up to three kinds of proof:

| Kind | Question | Example for IA-5 |
|---|---|---|
| **Configured** | Is it set up correctly? | Terraform shows secrets encrypted with a customer-managed key |
| **Tested** | Does it hold when attacked? | A scan from inside the sandbox finds no credentials |
| **Operating** | Is it working over time? | Logs show credentials issued, refreshed, and revoked |

Every control also records who is responsible: **AWS**, **this platform**, **the customer**, or shared.
Every test returns **pass**, **partial**, or **fail** against criteria written before the test runs.

## Working rules
Work one project at a time, in order. A project is done only when its acceptance checks pass, with evidence.
Each project also updates `docs/THREAT_MODEL.md` and the control matrix.

Control mappings below are drafts for the owner to review. The guide in `docs/references/` does not map its
recommendations to 800-53; that mapping is ours.

## Sequence
1. **Release 1, one complete path:** P0 → P1 → P2 → P3 → P4 → P5 → P6
2. **Release 2, ready for a team:** P7 → P8 → P9 → P10
3. **Later:** see the end of this file

**Release 1 goal:** a developer signs in, their sandboxed agent uses one MCP server through the gateway, and
the system produces evidence for the 12 controls below.

| Area | Controls |
|---|---|
| Access | AC-3, AC-4, AC-6 |
| Audit | AU-3, AU-9, AU-12 |
| Configuration | CM-7 |
| Identity | IA-2, IA-5, IA-9 |
| Protection | SC-7, SC-28 |

---

## Release 1

### P0: Repo baseline
- [ ] `LICENSE` (Apache-2.0), `SECURITY.md`, `.gitignore` (covers `.env`, Terraform state, evidence output)
- [ ] Replace the committed Roblox PDF with a link, unless we have permission to redistribute it
- [ ] CI on every push and PR: lint, tests, IaC scan, secret scan; dependencies pinned
- [ ] `docs/THREAT_MODEL.md` skeleton

**Acceptance:** CI is green on main; a planted fake secret in a test branch fails CI.

### P1: Gap assessment of the upstream registry (go / no-go)
No AWS spend. Pin the version assessed. The first look used commit `c263fc5` (2026-12-21).

- [ ] Scan its Terraform, then review by hand against the 12 controls
- [ ] Run it locally with Docker Compose. Confirm login, per-user credentials (against a mock vendor),
      tool permissions, revocation, and audit records actually work
- [ ] Confirm or correct the early findings, which came from reading code only:
  - no mention of 800-53, FedRAMP, or FIPS
  - some ARNs hardcoded to the commercial partition
  - outbound rules open to `0.0.0.0/0` on many services
  - ECS Exec enabled on many services
  - VPC flow logs off
  - many log groups kept for 30 days; audit tamper-evidence still on its roadmap
- [ ] Check whether agent identity is recorded separately from the human, and per run
- [ ] Look for existing tools that already do our evidence kit's job, starting with Google's CAGE and the
      verify command in Microsoft's Agent Governance Toolkit
- [ ] Estimate the monthly and per-test-day AWS cost of its ECS deployment

**Acceptance:** `docs/GAP_ASSESSMENT.md` rates each control as met, partly met, not met, or the customer's
job, with a file reference or test for each. It ends with a recommendation to **wrap**, **contribute upstream**,
**switch**, or **stop**, and the owner decides.

### P2: Evidence kit, first version
- [ ] Control catalog: one file per control with its statement, responsible party, and required proof
- [ ] Evidence record format: control, test, result, time, versions, and a hash of the raw output
- [ ] Test runner with one break-out test per layer:

| Layer | Test | Controls |
|---|---|---|
| Permissions | Call an unapproved tool; use access after it is revoked | AC-3, AC-6 |
| Sandbox | Install a package; reach a management or metadata service | CM-7, SC-7 |
| Credentials | Search the environment, files, and logs for secrets | IA-5 |
| Network | Reach the internet directly, then through an internal service | SC-7, AC-4 |
| Identity | Reuse one run's token in another | IA-9 |
| Audit | Alter logs; rebuild what the agent saw, tried, and was allowed to do | AU-3, AU-9, AU-12 |

- [ ] A deliberately weak local setup: an agent with fake keys in its environment and open internet access

**Acceptance:** every test fails against the weak setup for the expected reason, and each has a known-good
fixture it passes. A test that cannot run reports an error, never a pass.

Break-out tests run only against environments we own.

### P3: Hardened AWS deployment
Default target: ECS on Fargate, commercial AWS, written so GovCloud needs no redesign.

- [ ] OpenTofu module that wraps the upstream registry, pinned by version and image digest
- [ ] Private subnets, VPC endpoints, flow logs, and outbound traffic limited to approved destinations
- [ ] Customer-managed KMS keys for secrets, data, and logs
- [ ] Audit records copied to an S3 bucket with Object Lock that agents and the gateway cannot alter
- [ ] ECS Exec off by default; no hardcoded partition, region, or account
- [ ] Teardown command and a budget alarm

**Acceptance:** deploys to an empty test account and tears down cleanly from documented steps; the IaC scan
passes or each exception is documented; configured evidence exists for SC-7, SC-28, AU-9, and CM-7.
**Before the first deploy:** the owner approves the cost estimate from P1.

### P4: Identity and credentials
- [ ] Login through any standard OIDC provider; one provider tested end to end
- [ ] Each agent run has its own short-lived identity, tied to the person who started it
- [ ] A user connects one vendor account; the gateway stores and refreshes that credential
- [ ] Tools denied by default and allowed by group
- [ ] One command revokes a person's or a run's access

**Acceptance:** expired, wrongly signed, and wrong-audience tokens are rejected; one run's token does not work
in another; revoked access stops working within a documented time; every audit event names the person and
the agent.
**If the upstream registry can't separate runs,** record the gap and decide whether to extend it.

### P5: Agent sandbox
- [ ] A container for a coding agent with no credentials, a minimal image, and resource limits
- [ ] Network access only to the gateway, the model provider, and an allowlist
- [ ] Runs in AWS, where the network enforces the limits; a local version exists for testing
- [ ] Setup guide for Claude Code

**Acceptance:** the sandbox and network break-out tests pass from inside the running container, including the
indirect route through an internal service.

### P6: Release 1 evidence and write-up
- [ ] Run the full kit against the weak setup and the hardened deployment
- [ ] Side-by-side report: what failed, what held, and which controls each result supports
- [ ] Control matrix: control → responsibility → implementation → evidence → status
- [ ] Known gaps listed in a POA&M
- [ ] Quick-start guide and a short demo video

**Acceptance:** every "implemented" row links to passing evidence; every failure and partial result appears in
the report; someone other than the author can follow the quick start. Published evidence contains no account
IDs, ARNs, or names.

---

## Release 2

### P7: MCP hosting pattern
- [ ] Reusable module to run your own MCP server: private, own least-privilege role, pinned image
- [ ] Admission check before a server is exposed, using an existing scanner
- [ ] Alert or block when an approved server's tools change

**Acceptance:** a sample server deploys from the module and passes the kit; a changed tool description is caught.
**800-53:** CM-7(5), CM-8, SR-3, SR-11, AC-6

### P8: Monitoring and response
- [ ] Detections for denial spikes, unusual tool use, and attempts to reach blocked destinations
- [ ] Response runbook for an agent that exceeds its limits: preserve evidence, revoke, contain, review
- [ ] Human approval for actions that are high-impact or hard to reverse

**Acceptance:** a simulated rogue agent is detected and stopped, and its actions are rebuilt from the logs.
**800-53:** AU-6, SI-4, IR-4, IR-5

### P9: OSCAL and continuous evidence
- [ ] OSCAL component definition generated from the control catalog
- [ ] Scheduled evidence runs that show drift since the last run

**Acceptance:** output validates against the NIST schema; a deliberate misconfiguration shows up as drift.
**800-53:** CA-2, CA-5, CA-7

### P10: GovCloud
- [ ] Service and FIPS endpoint review; list of what differs from commercial AWS
- [ ] Deployment tested in GovCloud, if the owner has an account that may be used for this

**Acceptance:** tested in GovCloud, or clearly labeled "designed for, not tested".

---

## Later
- EKS deployment
- Run the evidence kit against Bedrock AgentCore and other gateways
- 800-171 crosswalk for contractors
- **CUI guard:** track what a session has read and block unapproved destinations afterward
- **Jev or another AI judge** as an advisory signal, never as the control that decides

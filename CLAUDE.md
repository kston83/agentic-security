# Agent Control Plane

A drop-in AWS platform for running MCP servers and AI coding agents, with company login, no credentials
exposed to agents, and NIST SP 800-53 evidence built in. It is planned on top of the open-source MCP Gateway &
Registry and adds a hardened deployment, an agent sandbox, and an evidence kit.
It demonstrates the controls it implements. It is not an authorized system.

## Read before working
1. `docs/PROJECTS.md`: project list, order, acceptance checks. The first unchecked project in **Sequence** is current.
2. `docs/DECISIONS.md`: decision log. Rows marked **Proposed** need the owner's confirmation.
3. `docs/references/README.md`: notes on the joint agentic AI guidance, the Roblox paper and talk, and related projects.

## Workflow
- Work one project at a time. Start in plan mode, propose the plan, wait for approval.
- Done means every acceptance check passes, with evidence shown.
- Each project updates `docs/THREAT_MODEL.md` and the control matrix.
- Commit at the end of each project and tick its boxes. Log deviations in `docs/DECISIONS.md`.
- Verify tool, SDK, and service behavior (AWS, the upstream registry, MCP SDK, Floci) against live docs or a
  cheap test. Say which you did. Final control evidence comes from real AWS, not an emulator.

## Non-negotiables
- **Synthetic data only.** No real credentials, CUI, PII, or customer data, anywhere.
- **No secrets in git, logs, or agent processes.** Secrets live in AWS Secrets Manager or in local
  `.env` files that are gitignored.
- **Fail closed.** If the gateway, broker, or registry (or a judge, if one is added) is unavailable, the call is denied.
- **Code owns policy.** Judges (Jev) return scores; thresholds live in one config file a human reviews.
- **Jev is parked.** The next two rules apply only if it returns.
- **Questions to Jev are drafted by Claude and edited by the owner.** Keep them in one file.
- **Pin the Jev model** and log the model ID returned. SDK log level is `warn` or `error`, never `info`/`debug`.
- **Never claim compliance the code doesn't show.** Control matrix rows link to evidence; gaps go in the POA&M.
- **Claude drafts control statements and threat-model entries; the owner reviews them.**

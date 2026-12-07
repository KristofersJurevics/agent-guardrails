# Security policy

## Reporting a vulnerability

Please report security problems privately through GitHub Security Advisories:
[open a private report](https://github.com/Saivignesh-1177/agent-guardrails/security/advisories/new)
(Security tab, then "Report a vulnerability"). Do not open a public issue for a suspected vulnerability.

A useful report has the commit or release you tested, the steps or input file that reproduce the problem,
and what you observed.

## Scope

This repository is an authorization layer for LLM agent tool calls. It is a portfolio project, not a hosted service.

In scope:

- The policy engine in `guardrails/`: a tool call that should be denied but is allowed, an SSRF, path or recipient check that can be bypassed, or a taint rule that fails to escalate.
- The audit log: an edit, deletion or reordering of records that `verify` does not report.

Out of scope:

- Weaknesses already listed under Limitations in the README (substring deny-lists for shell commands, DNS rebinding, an audit key stored with the agent). A new way around them is still welcome.

## What to expect

- An acknowledgement within 5 business days.
- A first assessment within 14 days, with a severity and a plan.
- A fix, or a written decision to accept the risk, published as a GitHub Security Advisory. You are credited
  unless you ask not to be.

Only the `main` branch and the latest release are supported. There is no bug bounty.

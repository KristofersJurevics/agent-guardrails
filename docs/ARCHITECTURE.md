# Architecture

Two modules, no dependencies. The guard sits between the agent loop and the tool implementations; it never
sees the model's reasoning, only the tool name, the arguments and the session state.

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    X["untrusted content<br/>enters context"] --> IU["Session.ingest_untrusted()"]
    M["LLM proposes<br/>tool + args"] --> TE["tainted_escalation()"]
    TE --> GC
    subgraph GC["Guard.check(): ordered, first failure wins"]
        direction TB
        C1["1. tool in policy (default deny)"] --> C2["2. deny_args substrings"]
        C2 --> C3["3. url: https, no userinfo,<br/>not private/metadata, allowlisted"]
        C3 --> C4["4. path: normalized inside sandbox_root"]
        C4 --> C5["5. to: every recipient matches a glob"]
        C5 --> C6["6. per-tool 60 s rate window"]
        C6 --> C7["7. risk high, or tainted and risk not low"]
    end
    IU -.->|taint| C7
    GC -->|"any check fails"| DENY["deny + reason"]
    C7 -->|yes| AP["approve"]
    C7 -->|no| C8{"tainted and tool not<br/>read_ / search_ / get_?"}
    C8 -->|yes| AP
    C8 -->|no| AL["allow"]
    DENY --> LOG["AuditLog.append()<br/>HMAC-SHA256 chain"]
    AP --> LOG
    AL --> LOG
```

## Modules

| File | What it does |
|---|---|
| [`guardrails/policy.py`](../guardrails/policy.py) | `ToolPolicy` (per-tool settings), `Session` (taint sources and per-tool call windows), `Guard.check()` (the ordered checks above), `tainted_escalation()` (stricter mode: once anything untrusted is in context, any allowed tool whose name doesn't start with `read_`, `search_` or `get_` needs approval). `_is_private_host()` uses `ipaddress` for private, loopback, link-local, reserved and unspecified addresses, plus `localhost`, `metadata.google.internal` and `*.internal`. `_check_path()` normalizes with `posixpath` after turning backslashes into slashes. |
| [`guardrails/audit.py`](../guardrails/audit.py) | `AuditLog`: each record holds `seq`, `ts`, the previous record's MAC and the event, and is MACed with HMAC-SHA256 over canonical JSON. `verify()` returns the index of the first record whose sequence, back-link or MAC doesn't check out. |
| [`demo.py`](../demo.py) | A scripted hijack: six tool policies, ten proposed calls, a taint event in the middle, then an edit to record #3 to show `verify()` catching it. |
| [`tests/test_guardrails.py`](../tests/test_guardrails.py) | 16 tests: allowlisted subdomains, look-alike domains, SSRF targets, userinfo tricks, non-https, path traversal variants, default deny, approval, taint escalation, rate window, case-insensitive deny args, audit edit, deletion and forgery. |

## Trust boundary

The guard trusts its own policy, the argument values as given, and the caller's taint bookkeeping. If the
agent loop forgets to call `ingest_untrusted()`, taint escalation can't fire. The audit key must come from
outside the agent process, otherwise whoever controls the agent can re-MAC the log.

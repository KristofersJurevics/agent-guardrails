# Contributing to agent-guardrails

Thanks for taking a look. The library is two files on purpose, so most contributions are one check, one test,
or one integration. Smaller, well-scoped tasks are tagged
[good first issue](https://github.com/Saivignesh-1177/agent-guardrails/labels/good%20first%20issue).

## Setup

No dependencies. Python 3.10 or newer.

```bash
git clone https://github.com/Saivignesh-1177/agent-guardrails && cd agent-guardrails
python -m venv .venv && . .venv/bin/activate      # Windows: .venv\Scripts\activate
python -m unittest -v
python demo.py
```

CI runs the same two commands on Python 3.10 and 3.12.

## Adding a check

1. Add the field to `ToolPolicy` in [`guardrails/policy.py`](guardrails/policy.py) with a default that keeps
   today's behaviour, so existing policies don't change meaning.
2. Add the check to `Guard.check()` in the right place. Checks run in order and the first failure wins; put
   cheap deny checks before the rate limiter so a denied call doesn't use up rate budget.
3. Return a `Decision("deny", reason, tool)` whose reason tells the model what was wrong without echoing
   secrets from the arguments.
4. Add tests for the bypass you are closing **and** for a legitimate call that must still pass. For URL and
   path checks, include encoding and look-alike variants.
5. If the demo should show it, add a line to `SCRIPT` in [`demo.py`](demo.py) and regenerate the README
   output block from a real run.

## Pull requests

- One change per PR, with what it blocks and an example call.
- No new runtime dependencies. An optional extra (for example a YAML loader) is fine if the core stays
  stdlib-only.
- Tests pass locally (`python -m unittest -v`) and `python demo.py` still runs.

## Reporting security problems

A bypass of a check is a security problem. Please don't open a public issue; use private reporting as
described in [SECURITY.md](SECURITY.md).

## Code of conduct

This project follows the [Contributor Covenant, version 2.1](https://www.contributor-covenant.org/version/2/1/code_of_conduct/).
See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for how to report a problem.

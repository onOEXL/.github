# OEXL community standards

This repository contains the default governance and community-health files for
the [OEXL organisation](https://github.com/onOEXL).

OEXL is the exchange layer for agentic outcomes: define the outcome, verify the
evidence, and settle the accepted result.

These defaults apply to OEXL repositories that do not provide a more specific
file of their own. Repository-local security, contribution, or ownership rules
take precedence where present.

## Repository boundary

- [`onOEXL/oexl`](https://github.com/onOEXL/oexl) contains public contracts,
  SDKs, hooks, integrations, examples, and documentation.
- `onOEXL/platform` contains the private hosted platform, matching engine,
  settlement implementation, operational tooling, and infrastructure.

Private services may depend on public packages. Public packages must not depend
on private implementation code.

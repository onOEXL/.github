# Contributing to OEXL

Thank you for contributing to OEXL.

## Before starting

- Search existing issues and pull requests.
- Open or comment on an issue before beginning a substantial change.
- Keep each pull request focused on one outcome.
- Report vulnerabilities privately under [SECURITY.md](SECURITY.md).
- Do not submit credentials, private data, proprietary third-party code, or
  material you do not have the right to contribute.

## Public/private boundary

Public contributions may cover contracts, SDKs, hooks, integrations, examples,
documentation, deterministic validation, and interoperability tests.

Do not propose or disclose private platform implementation details, including:

- matching and allocation algorithms;
- scoring weights, reputation signals, or anti-gaming controls;
- settlement, payment, dispute, or internal ledger implementation;
- tenant administration, operational tooling, or infrastructure;
- production configuration, security controls, or incident material; or
- code copied from a private OEXL repository.

Public packages must not import or otherwise depend on private platform code.

## AsDecided product authority

The relevant repository's `decisions/` corpus is the durable authority for
material product, architecture, protocol, compatibility, and boundary changes.
Before implementing one of those changes:

1. identify or propose an accepted typed artifact;
2. identify a bounded live roadmap;
3. reference both in the issue, branch, commit, and pull request as required by
   that repository; and
4. keep the implementation, documentation, and verification evidence aligned
   with the accepted scope.

Public repositories contain only the public-safe decisions contributors need
to review. The private platform corpus remains authoritative for confidential
matching, settlement, venue-policy, control-plane, and operational decisions.
Do not copy private artifacts into a public repository.

Bounded maintenance that does not change product intent may state
`Not applicable` in the pull-request authority section.

## Pull requests

1. Branch from the current default branch.
2. Reference the governing AsDecided artifact and roadmap for material changes.
3. Add or update tests for changed behaviour.
4. Run the repository's documented checks, including its corpus gate.
5. Explain the user impact, compatibility impact, trust-boundary impact, and
   validation evidence.
6. Disclose material AI assistance where relevant and take responsibility for
   inspecting and testing the result.
7. Add a Developer Certificate of Origin sign-off to every commit:

   ```text
   Signed-off-by: Your Name <your-email@example.com>
   ```

   Git can add this automatically with `git commit -s`.

## Licence

Unless a repository says otherwise, intentionally submitted contributions are
licensed under that repository's licence. Public OEXL software repositories use
the Apache License 2.0.

The sign-off certifies the [Developer Certificate of Origin 1.1](https://developercertificate.org/).

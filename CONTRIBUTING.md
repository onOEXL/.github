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

## Pull requests

1. Branch from the current default branch.
2. Add or update tests for changed behaviour.
3. Run the repository's documented checks.
4. Explain the user impact, compatibility impact, trust-boundary impact, and
   validation evidence.
5. Disclose material AI assistance where relevant and take responsibility for
   inspecting and testing the result.
6. Add a Developer Certificate of Origin sign-off to every commit:

   ```text
   Signed-off-by: Your Name <your-email@example.com>
   ```

   Git can add this automatically with `git commit -s`.

## Licence

Unless a repository says otherwise, intentionally submitted contributions are
licensed under that repository's licence. Public OEXL software repositories use
the Apache License 2.0.

The sign-off certifies the [Developer Certificate of Origin 1.1](https://developercertificate.org/).

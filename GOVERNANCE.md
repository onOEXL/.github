# OEXL governance

OEXL currently uses a maintainer-led governance model.

## Roles

- **Organisation owners** manage access, security, legal boundaries, and
  repository creation.
- **Maintainers** review changes, manage releases, and uphold repository
  invariants.
- **Contributors** propose changes through issues and pull requests.

Access is granted according to current responsibility, not as a permanent
status. At least one owner review is required for changes that affect security,
licensing, compatibility, payments, settlement, or the public/private boundary.

## Decisions

Routine changes are decided through pull-request review. Material product,
architecture, protocol, compatibility, boundary, or governance changes require
an accepted typed artifact and bounded live roadmap in the relevant
repository's AsDecided corpus before implementation.

The public and private repositories maintain separate visibility-appropriate
corpora. Public artifacts must explain the authority contributors need without
copying confidential platform decisions. The private platform corpus remains
authoritative for private implementation and operations.

Maintainers may decline changes that are correct in isolation but conflict with
the project's scope, safety model, compatibility commitments, or maintenance
capacity.

Pull-request titles and commits use the organisation's scoped Conventional
Commit standard. Because squash merges are the only merge method, the validated
pull-request title becomes the permanent default-branch commit header.

## Releases

Releases must be reproducible from a protected branch or tag, pass required
checks, and identify compatibility or security implications. Public interfaces
must use semantic versioning once declared stable.

## Boundary rule

The public repositories define interoperable interfaces. They do not define or
disclose the private platform's matching, settlement, tenancy, or operational
implementation. Private services may consume public packages; public packages
must never depend on private code.

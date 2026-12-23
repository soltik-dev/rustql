# Code signing policy

**Status:** RustQL packages are not signed yet. The project intends to apply to
the [SignPath Foundation](https://signpath.org), which signs open source
software for free. If it is accepted, the Windows packages will be signed
under the policy below, and this page and the release notes will carry the
attribution the foundation asks for:

> Free code signing provided by [SignPath.io](https://signpath.io), certificate
> by [SignPath Foundation](https://signpath.org)

Windows will then show *SignPath Foundation* as the publisher of RustQL.

## What gets signed

Only the Windows packages published on
[GitHub Releases](https://github.com/soltik-dev/rustql/releases): the
installer and `rustql.exe`.

- They are built from this repository by the
  [Release workflow](.github/workflows/release.yml) on GitHub's own machines,
  never on a personal computer.
- They only contain open source code: RustQL (GPL-3.0-or-later) and the
  dependencies pinned in [Cargo.lock](Cargo.lock).
- Changes reach the `main` branch only through pull requests that pass the
  automated tests.
- Every release is approved for signing by hand.

## Team roles

| Role | Members |
|---|---|
| Committers and reviewers | [dukerth](https://github.com/dukerth) |
| Approvers | [dukerth](https://github.com/dukerth) |

Contributions from anyone else are reviewed by a committer before they are
merged. Everyone with a role must use multi-factor authentication for GitHub
and SignPath.

## Privacy

This program will not transfer any information to other networked systems
unless specifically requested by the user or the person installing or
operating it. See the [privacy policy](PRIVACY.md).

## Checking a download

Every release includes `SHA256SUMS` with the checksums of its packages. To
report a package that looks tampered with,
[open an issue](https://github.com/soltik-dev/rustql/issues).

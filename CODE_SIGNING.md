# Code signing policy

## Current status

This independent MIT edition is being prepared for a SignPath Foundation
application. Approval and signing are **not yet granted**. Current previews
are unsigned. We do not claim that SignPath signs the commercial website builds.

If approved and integrated, the attribution will be:
“Free code signing provided by SignPath.io, certificate by SignPath Foundation”.
That describes the proposed service, not the current signature status.

## Team roles

Author / committer: Evgeniy Mamonov (`evgeniymamonov1988z-creator`).
Reviewer of external contributions: Evgeniy Mamonov.
Release-signing approver: Evgeniy Mamonov.

All maintainers must enable multi-factor authentication on GitHub and SignPath
before signing is activated. Signing requests must require manual approval.
SignPath permissions, artifact rules and CI integration will be configured only
after acceptance; they are not represented as already active.

## Build origin and scope

The application includes a three-day demo and local paid-activation checks.
Their acceptability for Foundation signing has not been confirmed. MIT source
rights are unchanged; no eligibility claim is made.

Only this repository's source and build scripts may produce the project's
signed artifacts. The `oss-build.yml` workflow creates Ekrannik.exe with product
name `Ekrannik` and product/file version `0.1.0.0`. No website deployment is used.
Third-party FFmpeg binaries are not signed with this project's signing service.
See [Third-party notices](THIRD_PARTY_NOTICES.md).

## Privacy

See [Privacy policy](PRIVACY.md). This edition sends no launch analytics.
External dependency downloads require user action/permission as described there.

## Reports

Report security or signing concerns to info@evgeniymamonov.com.

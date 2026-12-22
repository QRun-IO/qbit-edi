# Contributing

Follow [QQQ contributing guidance](https://github.com/QRun-IO/qqq/blob/develop/CONTRIBUTING.md).

Use Java 21 and `./mvnw verify`, and follow local Checkstyle. Create feature branches from `develop` and target `develop` with PRs. See [AGENTS.md](AGENTS.md) for architecture, naming, security and release conventions, and [the design](https://github.com/QRun-IO/qqq/pull/1137) before extending the qbit.

## Submitting changes for QQQ 4.3

Use Java 21 and the [candidate dependencies](README.md). Run `bash ./mvnw -B verify` from the repository root.
Include the test results and any skipped checks in your Gitea pull request.
Use Conventional Commits. Sign your commits and add a Developer Certificate of Origin (DCO)
sign-off with `git commit -S -s` if you can [certify your contribution](https://developercertificate.org/).

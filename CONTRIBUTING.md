# Contributing

Thanks for your interest in helmut.cloud.

## Before you start

- For bigger changes, open an issue first so we can agree on the approach.
- Security issues: see [SECURITY.md](SECURITY.md), never a public issue.

## Pull requests

1. Fork the repository and create a branch from the default branch.
2. Keep changes focused; one topic per pull request.
3. Run the checks the repository uses locally (see `README.md`, usually `make lint`, `make test` or the `package.json` scripts).
4. Describe what changed and how you tested it.

All pull requests run the `OSS checks` workflow (secret scan, static analysis, dependency licenses). New dependencies must use a
license from the allowlist in `.github/workflows/oss-checks.yml`.

## Contributor License Agreement

No CLA is required. Sign off your commits (`git commit -s`) to certify the [Developer Certificate of Origin](https://developercertificate.org/).

## License

By contributing you agree that your contribution is licensed under the MIT license of this repository (see [LICENSE](LICENSE)).
See also the [trademark policy](https://github.com/moovit-sp-gmbh/hcloud-docs/blob/main/TRADEMARKS.md).

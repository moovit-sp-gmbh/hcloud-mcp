# Security Policy

## Reporting a vulnerability

Please **do not** open a public issue for security problems.

Report vulnerabilities privately through GitHub: open the **Security** tab of this repository and click
**Report a vulnerability** ([GitHub docs](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability)).

Please include:
- the affected component and version (platform release or commit),
- steps to reproduce or a proof of concept,
- the impact you expect.

## What happens next

| Step | Target |
|---|---|
| Acknowledgement of your report | within 3 business days |
| Initial assessment and severity (CVSS) | within 10 business days |
| Fix for critical and high issues | as fast as possible, usually within 30 days |

We fix the issue in the supported releases, deploy the fix to the helmut.cloud SaaS **before or together with** publishing it,
and then publish a GitHub Security Advisory (with CVE where applicable) and release notes. We credit reporters who want to be credited.

## Supported versions

Security fixes are provided for the latest platform release. See `UPGRADING.md` in the Helm chart repository for the upgrade policy.

## Scope

In scope: the code in this repository and the official container images and Helm chart built from it.
Out of scope: denial of service by volume, social engineering, findings that require a compromised host or cluster admin rights,
and third-party services operated by you.

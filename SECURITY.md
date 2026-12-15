# Security Policy

This is the default security policy for repositories in the `vulpi-apps` organization. A
repository may ship its own `SECURITY.md`, which takes precedence (for example
[`vulpi-apps/vulpi`](https://github.com/vulpi-apps/vulpi/blob/main/SECURITY.md)).

The project is young, maintained by a small team, and has not had an independent security audit.
Targets below are best-effort, not guarantees.

## Supported Versions

Only the latest released minor line of each repository receives security fixes (pre-1.0). See each
repository's releases page and, for the framework, its
[security release policy](https://github.com/vulpi-apps/vulpi/blob/main/docs/SECURITY_RELEASE_POLICY.md).

## Reporting a Vulnerability

Report privately through **GitHub Security Advisories** on the affected repository
(`Security` tab, `Report a vulnerability`). Do not open public issues, pull requests, or
discussions for unpatched vulnerabilities.

Include: affected repository and version, reproduction steps, platform, and impact.

If a repository does not offer private reporting, open a minimal public issue asking maintainers
to enable it, without any vulnerability details.

## Response Targets

| Stage                                  | Target                                            |
|:---------------------------------------|:--------------------------------------------------|
| Acknowledge the report                 | Within 2 business days                            |
| Initial triage and severity assessment | Within 7 days                                     |
| Fix for critical/high severity         | Within 30 days of triage                          |
| Fix for medium/low severity            | Within 90 days of triage, or next regular release |
| Status updates to the reporter         | At least every 14 days until resolved             |

## Disclosure and Announcements

We use coordinated disclosure: a fix and advisory are published together, no later than 90 days
after the report by default (earlier if actively exploited), crediting the reporter unless they
prefer anonymity. Fixes are announced through a published GitHub Security Advisory and the
release notes of the fixed release.

## Code Review of Sensitive Paths

Security-sensitive code (WebView bridge, capabilities, IPC, updater, sidecar and confinement
code, CI workflows) is covered by `CODEOWNERS` in the repositories that contain it, so changes
require review from a designated owner.

## Safe Harbor

Good-faith research that follows this policy will not be pursued legally by the maintainers.

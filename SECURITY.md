# Security policy

## Reporting a vulnerability

Report a vulnerability privately through GitHub: open the Security tab of this repository and choose "Report a vulnerability" (https://github.com/TheBenMeadows/HostedFiles/security/advisories/new). Do not open a public issue for a security problem.

A report should name the file or URL, the steps that show the problem, and what an attacker gains.

## Scope

In scope: the files hosted in this repository.

## Checks that run

- OpenSSF Scorecard (`.github/workflows/scorecard.yml`), weekly and on every push to `master`, with results published to the Scorecard API and uploaded to code scanning.
- Dependabot (`.github/dependabot.yml`): weekly update pull requests for the GitHub Actions in the workflows, each held until the release is 7 days old.

## Known, accepted risks

None is recorded.

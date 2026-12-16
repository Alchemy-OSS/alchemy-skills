# Security policy

These skills tell AI agents how to use Alchemy, so a bad instruction here can
reach real game servers. We take reports about their security seriously and are
grateful to everyone who reports a problem responsibly.

## Reporting a problem

**Do not open a public GitHub issue, pull request or discussion for a security
problem.**

Use GitHub's private vulnerability reporting for this repository: open the
**Security** tab and choose **Report a vulnerability**. Only the maintainers
can read the report. A problem in the Alchemy platform itself, and not in these
skills, belongs in the main repository,
[Alchemy-OSS/alchemy](https://github.com/Alchemy-OSS/alchemy), which takes
reports the same way.

Please include:

- which skill it affects and what it makes an agent do;
- the steps to reproduce it;
- what an attacker could achieve, and any conditions it needs.

Never put a real API key in a report. If a key was exposed, delete it in the
Alchemy panel under Account, API keys, and create a new one.

## What happens next

- We acknowledge your report within 3 business days.
- We confirm or rule out the problem and tell you our assessment and the
  planned fix, usually within 10 business days.
- We ask that you give us a reasonable time to fix the problem, normally up
  to 90 days from your report, before you disclose it publicly.

## Supported versions

Only the latest version on the `main` branch receives security fixes.

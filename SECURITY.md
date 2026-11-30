# Security policy

This policy covers every public repository under
[github.com/yagneshkumarkoduru](https://github.com/yagneshkumarkoduru) that does
not define its own.

## Supported versions

Only the `main` branch is supported. There are no release branches; fixes land
on `main`.

| Version | Supported |
| --- | --- |
| `main` | Yes |
| Older commits, tags and forks | No |

## Reporting a vulnerability

Please do not open a public issue, pull request or discussion for a security
problem.

1. **Preferred: GitHub private vulnerability reporting.** Open the affected
   repository, go to the **Security** tab and choose **Report a vulnerability**.
   The direct link is
   `https://github.com/yagneshkumarkoduru/<repository>/security/advisories/new`.
2. **Fallback: email** [yagneshkumarkoduru@gmail.com](mailto:yagneshkumarkoduru@gmail.com)
   with the subject `Security: <repository>`.

A useful report includes:

- the repository and commit SHA you tested;
- what the problem is and what an attacker could do with it;
- steps or a minimal proof of concept to reproduce it;
- any fix or mitigation you suggest.

## What to expect

These are research repositories maintained by one person, so the targets are
modest:

- an acknowledgement within 7 days;
- a first assessment (accepted, needs more information, or out of scope)
  within 21 days;
- a fix or mitigation on `main` when practical, with disclosure timing agreed
  with you first.

You will be credited in the advisory unless you ask not to be.

## Scope

In scope:

- code, scripts, firmware, RTL and CI workflows in these repositories;
- secrets, tokens or personal data committed by mistake;
- the portfolio site source, including its HTTP headers and Content Security
  Policy (`vercel.json`).

Out of scope:

- a published number you cannot reproduce: please use the
  **Reproducibility report** issue template instead;
- vulnerabilities in third-party dependencies, which should go to the upstream
  project (do tell me if a version pinned here is affected);
- denial of service against the hosted site, social engineering, and physical
  attacks.

The code in these repositories is research code. It is not certified for, and
should not be deployed in, safety-critical systems.

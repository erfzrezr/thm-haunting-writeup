# Security Policy

This repository is maintained by a security engineer. Reports are read and acted on.
Please follow the process below so that a fix can ship before details become public.

## Supported versions

| Version | Supported | Notes |
| --- | --- | --- |
| `main` (latest commit) | Yes | Fixes land here first. |
| Latest tagged release | Yes | Receives security patches. |
| Previous minor release | Security fixes only | Until the next minor is tagged. |
| Older releases | No | Upgrade to a supported version. |

If the repository has no tagged releases yet, only `main` is supported.

## Reporting a vulnerability

**Do not open a public issue for a security problem.** Public issues disclose the
flaw to everyone before a patch exists.

Use GitHub private vulnerability reporting:

1. Open the repository on GitHub.
2. Go to the **Security** tab.
3. Click **Report a vulnerability**.
4. Fill in the advisory form and submit.

That creates a private security advisory visible only to you and the maintainer.
Discussion, patch review, and the CVE request (if one applies) all happen inside
that advisory.

If the **Report a vulnerability** button is not visible, private reporting has not
been enabled on this repository. In that case open a normal issue containing **no
technical detail**, one line asking for a private channel, then wait for a reply
before sending anything further. Non-sensitive follow-up can also go through a
direct message on [LinkedIn](https://www.linkedin.com/in/jihad-daab).

Reports are not accepted by email.

### What to include

A report is easier to triage and fix when it contains:

- Affected version, commit SHA, or release tag.
- Component or file path, if known.
- Vulnerability class (for example: injection, broken access control, SSRF, deserialization, secret exposure).
- Steps to reproduce, in order. A minimal proof of concept is better than a long one.
- Observed impact, and what an attacker gains.
- Environment: operating system, runtime version, relevant configuration.
- Your assessment of severity, ideally as a CVSS v3.1 vector. A disagreement on severity is fine and gets discussed.

Redact any real credentials, personal data, or customer data from logs and
screenshots before attaching them.

## Response targets

| Stage | Target |
| --- | --- |
| Acknowledgement of your report | Within 72 hours |
| Initial triage, severity assessment, and validity decision | Within 7 days |
| Fix or documented mitigation plan | Communicated at triage, tracked in the advisory |
| Public advisory and credit | On patch release, or at the end of the disclosure window |

Progress updates are posted in the advisory thread. If 7 days pass with no
acknowledgement, send a short reminder through the advisory or the LinkedIn
channel above.

## Coordinated disclosure

- The disclosure window is **90 days** from the acknowledgement date.
- Please keep details private until a patch is released or the window closes, whichever comes first.
- If a fix needs longer than 90 days, an extension is requested in the advisory with a reason and a date. It is not assumed.
- If the flaw is already public or under active exploitation, that is stated in the report and the timeline compresses to whatever the situation allows.
- Reporters are credited in the advisory and release notes by the name or handle they choose. Anonymous credit is available on request.

## Safe harbour

Good-faith security research on this project is welcome. Research is treated as
authorised, and no legal action or law-enforcement referral will be initiated by
the maintainer, when all of the following hold:

- You act in good faith and report promptly through the channel above.
- You test only against your own installation or infrastructure you own or control.
- You do not access, modify, exfiltrate, or retain data belonging to anyone else. Stop at the first proof of access and report it.
- You do not degrade availability: no denial of service, resource exhaustion, spam, or bulk automated scanning against third-party deployments.
- You do not use social engineering, phishing, or physical attacks against any person.
- You respect the disclosure window and do not extort, threaten, or condition disclosure on payment.

Safe harbour is limited to the maintainer of this repository. It cannot bind
third parties, hosting providers, upstream dependencies, or anyone running their
own deployment of this code. If your research touches infrastructure you do not
own, you need that owner's authorisation as well.

## Out of scope

The following are not treated as vulnerabilities in this repository:

- Findings in third-party dependencies with no exploitable path through this code. Report those upstream; a note here is still appreciated.
- Automated scanner output submitted without a working proof of concept or a demonstrated impact.
- Missing hardening headers, cookie flags, or TLS configuration on demonstration or example deployments that hold no real data.
- Self-XSS, or attacks requiring the victim to paste attacker-supplied code into a console.
- Issues that require a fully compromised host, a rooted device, a malicious local administrator, or physical access.
- Clickjacking or missing rate limits on pages and endpoints with no state-changing action.
- Denial of service through unrealistic input volume, resource exhaustion, or brute force.
- Outdated browser or runtime versions that are past end of life.
- Content spoofing or text injection with no script execution and no privilege effect.
- Vulnerabilities in intentionally insecure code: lab targets, exploit samples, and vulnerable-by-design test fixtures. Where such code exists it is clearly marked in its own directory. Do not deploy it on a network you care about.
- Reports about missing security policies, licences, or repository settings.

Anything not listed above is in scope. When in doubt, report it.

## No bounty

There is no bug bounty programme and no monetary reward. Credit in the advisory
and the release notes is offered instead.

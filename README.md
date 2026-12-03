# TaskAccess: AI task eligibility from Nigeria

**Live checker:** https://dirichiakujuobi-ctrl.github.io/ai-task-eligibility-checker/



**Can I do this AI task from Nigeria?** TaskAccess is a small, free checker that puts current platform evidence, location rules, sign-up status and official links in one place. It is built to help people check before they spend hours on an application or trust a viral pay claim.

## Use it

Open [index.html](./index.html) in a browser. It has no framework, build step, account, analytics or backend. To run it from a local server, run `python3 -m http.server 8000` in this folder, then open `http://localhost:8000`.

The checker currently covers Nigeria. Search by platform or skill, filter by evidence status, open the source, and use “Suggest a correction” to report a change. Its cards distinguish a role that explicitly lists Nigeria from a company-wide policy, an observed signup block, a waitlist, and cases where public evidence is insufficient.

## Snapshot: 3 December 2026

| Platform | What the evidence says | Scope |
| --- | --- | --- |
| Turing | Nigeria is listed for the LLM Agentic Trainer role. It asks for 20–40 hours/week and four hours of Pacific Time overlap; no rate appears on that listing. | One role, not all Turing work. [Official listing](https://work.turing.com/r/xD4QM-NHrZ) |
| Outlier | Nigeria does not appear in the published work-country list. Its policy says VPNs may not mask presence in a restricted country; it may verify identity and location. | Published country list and policy. [Official guidelines](https://outlier.ai/legal/flexible-working-guidelines) |
| Alignerr | A signup screen showed “Location Denied” during a check from Nigeria. | One observed result, not an official country-wide policy. [Official onboarding process](https://www.alignerr.com/process) |
| CrowdGen by Appen | The cited Pro page does not confirm Nigeria eligibility for a particular project. CrowdGen Pro is invite-only. | Check each project for location and payment details. [Pro information](https://crowdgen.com/pro-coding/) · [Contributor page](https://crowdgen.com/experts/) |
| RWS TrainAI | Its live portal says new sign-ups are paused and offers a waitlist. | Current signup status, not a Nigeria-specific decision. [Official portal](https://app.tai.rws.com/) |

Eligibility and projects change. These statuses were checked on the date above; they are not job offers, approval guarantees, or earnings promises. No pay estimate is shown unless an official, current role publishes it. Always open the source before applying.

## How to maintain the evidence

1. Open the linked official source. Do not infer country eligibility from a general “remote” statement, another role, or an old screenshot.
2. Update the matching entry in the `P` array in `index.html`. Keep the scope clear: role-specific, policy-wide, observed, paused, or unconfirmed.
3. Set the checked date to the day you verified it, keep the official source link beside the claim, and remove claims the source no longer supports.
4. Commit the change with a short explanation. If you are unsure, open an issue instead of guessing.

Corrections and new official sources are welcome through [GitHub Issues](https://github.com/dirichiakujuobi-ctrl/ai-task-eligibility-checker/issues/new?title=Eligibility%20update&body=Platform%3A%0ACountry%3A%20Nigeria%0AWhat%20changed%3A%0AOfficial%20source%20URL%3A%0ADate%20checked%3A).

## Safety and privacy

The app is a static page. It does not collect personal details or ask for platform passwords, identity documents, or sign-in codes. Do not use a VPN to misrepresent your location where a platform forbids it. Keep one-time passwords private and apply through the official links.

TaskAccess is an independent community project and is not affiliated with the listed companies. It provides evidence, not legal, employment, or income advice.

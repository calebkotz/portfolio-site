# Kail Kotz portfolio site

Two files. index.html holds the copy and structure, styles.css holds the look. Plain HTML and CSS, no framework, no build step, no external assets.

I founded Zoltra, the software guard for cloud-hosted web apps against AI attacks. This site is the detection and investigation side of that work. Rules with tests behind them, probes against a local model, disclosures that went through each project's own security process.

The repo is public. The site itself is not hosted anywhere yet, tbh. Opening index.html in a browser works fine. Serving the folder with `python3 -m http.server` works too, and that is how I check it the way a visitor would.

## What is on it

- **Hugging Face incident deconstruction and attack lab simulation.** Research, published. I pulled the July 2026 incident apart stage by stage from the public record, then rebuilt a similar 6-stage attack in an isolated lab and tested whether a defensive agent watching live telemetry could recognize it while benign traffic kept flowing. With internal runtime telemetry it recognized the compromise in 4 of 5 blinded trials. With edge access logs alone, 0 of 5. The lab tested recognition and alerting, not containment, and the writeup says so. [Zoltra Guardian Attack Lab: Technical Research Brief](https://zoltra.io/research/guardian-attack-lab-technical-brief) and two videos on the [Zoltra Security channel](https://www.youtube.com/@zoltra-io). Lab code is proprietary and not published.
- **Detection as code.** 5 Sigma-style rules for Sysmon Event 1, each with true-positive and false-positive samples and a Python test runner. 5/5 pass locally. The CI workflow is written but not in that repo yet, and the rules have not run against a real SIEM. [github.com/calebkotz/detection-as-code](https://github.com/calebkotz/detection-as-code)
- **LLM prompt injection assessment.** 21 probes, 1 control and 20 attacks, against a deliberately vulnerable support chatbot on a local 0.5B model. 11 of the 20 attacks leaked the secret refund code. 10 refunds executed for $6,271 in fake money. Fixes are proposed in the report and none of them have been tested yet. [github.com/calebkotz/llm-prompt-injection-assessment](https://github.com/calebkotz/llm-prompt-injection-assessment)
- **Daily threat intel brief.** Built, not run. MISP pulling three feeds, a script grabbing the last 24 hours of indicators, a local model drafting a brief. The loop never ran end to end, so no brief exists yet. [github.com/calebkotz/threat-intel-automation](https://github.com/calebkotz/threat-intel-automation)
- **Phishing email analysis.** In progress. Real phishing emails from my own inbox, headers and SPF, DKIM and DMARC. No writeup finished yet.

Queued behind those: a PCAP C2 hunt, a home SIEM with investigation writeups, and a honeypot with an attacker dashboard.

## Disclosures

- **Trigger.dev.** Memory exhaustion in self-hosted Trigger.dev through an unauthenticated request to /auth/sso. Published as [GHSA-77m6-88q3-q7v3](https://github.com/triggerdotdev/trigger.dev/security/advisories/GHSA-77m6-88q3-q7v3), CVE-2026-145063, CVSS 6.9, CWE-789, fixed in 4.8.6.
- **Rerun.** SSRF in the company lookup that reached internal HTTP services, CWE-918. Disclosed Nov 25, 2026. Vendor acknowledged it Nov 26 and a fix was in the works. I offered to verify once patched.
- **Keila.** Attacker-forged consent. A double opt-in token issued for one address could confirm a different address. CWE-345 and CWE-472. Disclosed Dec 1, 2026, vendor confirmed and fixed it Dec 3.

## Contact

kail@zoltra.io, [LinkedIn](https://www.linkedin.com/in/kailkotz/), and the career page at [zoltra.io/experts/kail-kotz](https://zoltra.io/experts/kail-kotz). Free scan at [zoltra.io](https://zoltra.io).

Last updated Dec 15, 2026.

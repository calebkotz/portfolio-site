# Kail Kotz SOC Portfolio Site

Static site, two files, no framework, no build step, no external assets. Local only, not published.

## Files

- `index.html`: all copy and structure
- `styles.css`: light, clean theme

## Preview locally

Open `index.html` in a browser, or serve it with `python3 -m http.server` from this folder.

## Publish (when Kail says go)

Cheapest path is GitHub Pages, free:

1. Create a repo (for example `kailkotz.github.io`, or any repo with Pages enabled).
2. Push these two files to it.
3. Enable Pages in the repo settings. Site goes live at `https://kailkotz.github.io/` (or the repo's Pages URL).

Alternatives that also cost nothing: Netlify Drop (drag the folder onto drop.netlify.com) or Cloudflare Pages. Do not pay for hosting for this.

## Before publishing

The site is not a proof portfolio until the finished projects are linkable. At minimum, push detection-as-code and the LLM prompt injection report to GitHub first, then add "View repository" / "Read report" links to those cards. Do not invent URLs. Do not publish with dead links.

## Verified facts (Dec 11, 2026)

- **Trigger.dev: PUBLISHED.** Memory exhaustion via unauthenticated request to /auth/sso. GHSA-77m6-88q3-q7v3, CVE-2026-145063, CVSS 6.9, CWE-789, fixed in 4.8.6. Verified from Kail's Nov 20 sent email to chris@rdrn.me and from public CVE records.
- **Rerun (not Resend): DISCLOSED.** SSRF, Medium, CWE-918, in the company lookup reaching internal HTTP services. Disclosed Nov 25 to help@rerun.build, vendor acknowledged Nov 26, fix in the works. Kail offered to verify once patched (Dec 2 follow-up).
- **Keila: FIXED.** Attacker-forged consent, double opt-in token issued for one address could confirm a different address. CWE-345, CWE-472. Disclosed Dec 1, vendor confirmed and fixed Dec 3.
- **LLM prompt injection assessment: DONE.** Local vulnerable demo app (fake support chatbot, Qwen2.5-0.5B-Instruct via llama.cpp). 21 probes, 1 control + 20 attacks. Secret refund code leaked in 11 of 20 attacks. 10 refunds executed, $6,271 fake money, including one with a fake code. OWASP LLM01, LLM02, LLM05, LLM06, LLM07, LLM10 confirmed.
- **Detection as code: DONE.** 5 Sigma-style rules for Sysmon Event 1 (T1059.001, T1003.001, T1053.005, T1070.001, T1105). True-positive and false-positive fixtures per rule, Python test runner, 5/5 pass. A GitHub Actions workflow is written but has never run, nothing is on GitHub yet. Not yet validated against a real SIEM.
- **Daily threat intel brief: BUILT, not run end to end.** MISP stack, 7 services, loopback port 18080. 3 feeds verified live Dec 11 (CIRCL OSINT, Feodo Tracker, Emerging Threats). Local LLM is set to write a daily brief at 07:00. Caught abuse.ch moving URLhaus/ThreatFox behind a free Auth-Key (old URLs return 410). Never booted end to end, no Docker in the build environment.
- **Phishing email analysis: IN PROGRESS.**
- **Queued:** PCAP C2 hunt (parked until an isolated VM exists), Home SIEM, Honeypot (needs a VPS decision).
- **Zoltra claims:** scan, investigate, fix via pull request, verify with a receipt; find-fix-verify; free scan at zoltra.io. All match Zoltra's positioning.

# CVE-2026-18407: wkhtmltopdf Node wrapper option-key command injection (defensive notes)

Defensive companion to the HOL writeup: **[CVE-2026-18407: wkhtmltopdf Node wrapper runs option keys as commands](https://hol.org/blog/wkhtmltopdf-18407-command-injection)**

This repository contains no exploit code, payloads, or reproduction steps. It summarizes the public advisory and collects the checks and mitigations from the HOL post.

## Summary

| Field | Value |
| --- | --- |
| CVE | CVE-2026-18407 |
| Product | `wkhtmltopdf` npm package (the Node.js wrapper around the wkhtmltopdf CLI) |
| Affected versions | 0.3.0 through 0.4.0 inclusive |
| Platforms | macOS and Linux. Windows spawns the converter without a shell and is not expected to be exploitable. |
| Severity | CVSS 4.0 9.3 (Critical), assigned by Fluid Attacks as CNA |
| Fixed version | None as of December 12, 2026 |
| Known exploitation | No evidence of in-the-wild exploitation; not on the CISA KEV list. EPSS 0.87% (30-day, December 11, 2026). |

The wrapper turns every key of the options object into a command-line flag and runs the result through a shell. Values are partially quoted, but option names are not quoted or validated. If untrusted input can control the keys of that options object, it can run commands with the privileges of the Node.js process. The standalone wkhtmltopdf binary is not the affected component.

## What to do now

There is no patched release, so protection has to live in your application:

1. Run `npm ls wkhtmltopdf` to find out whether 0.3.0 to 0.4.0 is in your dependency tree.
2. Find every place that builds the options object passed to the wrapper.
3. Build that object yourself from an allowlist of the options your app actually uses. Never pass request bodies, parsed JSON, or other user-derived objects as the options.
4. Run PDF generation as an unprivileged user with restricted disk, environment, and network access.
5. Upgrade as soon as a fixed release is published.

See [MITIGATION.md](MITIGATION.md) and [DETECTION.md](DETECTION.md) for details.

## How HOL Guard helps

AI coding agents and tool-calling agents often install npm packages and wire request data into library calls on your behalf. HOL Guard sits between the agent and your machine and checks risky steps before they run, such as adding a dependency with a known critical CVE or a tool call that spawns a shell with unexpected arguments. Guard can flag or block the step that pulls in an affected `wkhtmltopdf` version, so you can review it first.

- Guard record for this CVE: https://hol.org/guard/security/cves/CVE-2026-18407-node-wkhtmltopdf-030-through-040-command
- Download HOL Guard (free): https://hol.org/guard/install
- After installing, run `hol-guard doctor` to confirm the background daemon is up and intercepting.

## References

- HOL writeup: https://hol.org/blog/wkhtmltopdf-18407-command-injection
- HOL Guard CVE record: https://hol.org/guard/security/cves/CVE-2026-18407-node-wkhtmltopdf-030-through-040-command
- Tenable CVE entry: https://www.tenable.com/cve/CVE-2026-18407

Maintained by [Hashgraph Online (HOL)](https://hol.org).

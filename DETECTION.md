# Detection notes for CVE-2026-18407

Source: [HOL writeup](https://hol.org/blog/wkhtmltopdf-18407-command-injection). These are defensive monitoring ideas, not a test procedure.

## Inventory

- Search lockfiles (`package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`) for `wkhtmltopdf` at 0.3.0 to 0.4.0.
- Use your SCA or dependency scanning tool to alert on CVE-2026-18407.

## Code review signals

- Calls to the wrapper where the options argument comes from `req.body`, `req.query`, `JSON.parse` of external input, or spreads of such objects.
- Options objects built with dynamic keys from user input instead of a fixed allowlist.

## Runtime signals

- Unexpected child processes spawned by the Node.js process that normally only launches the wkhtmltopdf converter, especially shells or network tools.
- Outbound connections, file reads of secrets, or new files written by the PDF service user that do not match normal rendering activity.
- Request logs showing options payloads with unusual or non-option key names sent to PDF endpoints.

## Exploitation status

As of December 12, 2026 there is no evidence of exploitation in the wild and the CVE is not on the CISA KEV list. A public PoC exists in the advisory, so treat exposed endpoints as a priority.

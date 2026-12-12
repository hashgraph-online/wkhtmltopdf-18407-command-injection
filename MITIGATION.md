# Mitigation for CVE-2026-18407

Source: [HOL writeup](https://hol.org/blog/wkhtmltopdf-18407-command-injection). No fixed version of the `wkhtmltopdf` npm package exists as of December 12, 2026, so every application using 0.3.0 to 0.4.0 has to add its own protection.

## 1. Confirm exposure

- Run `npm ls wkhtmltopdf` in each service. Only versions 0.3.0 through 0.4.0 are affected. The post reports 0.2.1 did not behave the same way.
- The package can sit deep in a dependency tree, so check lockfiles too, not just direct dependencies.
- Windows hosts spawn the converter without a shell and are not expected to be exploitable. macOS and Linux hosts are.

## 2. Control the options object

- List every call site that passes an options object to the wrapper.
- Define an allowlist of the option names your application really uses (for example page size or margins) and construct a fresh object containing only those keys.
- Never pass a request body, query object, parsed JSON, or any object derived from user input as the options argument. Untrusted keys are the risk here, not only untrusted values.
- Validate the values you keep against expected types and formats.

## 3. Limit the blast radius

- Run PDF generation as a dedicated, unprivileged user.
- Restrict the filesystem, environment variables, and network that process can reach. Anything it can access would be reachable by injected commands.
- Keep secrets out of that process's environment where possible.

## 4. Longer-term fix

The advisory's recommended code fix is to stop building a shell command string, pass arguments to the child process as an array, and allowlist acceptable option keys. If you maintain a fork or wrapper, apply that change. Otherwise upgrade as soon as an upstream release ships, and keep the measures above until then.

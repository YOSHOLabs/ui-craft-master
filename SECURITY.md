# Security Policy

## Scope

`ui-craft-master` consists exclusively of static Markdown instructions and design/audit checklists. It contains **no executable code, no build scripts, no runtime network fetches, and no telemetry**.

## Reporting a Vulnerability

If you discover a security concern in this repository—such as an unsafe code recommendation, a prompt-injection vector, or accidental exposure of sensitive information—**please do not open a public issue**.

Report it privately via GitHub **Private Vulnerability Reporting**:

1. Open the repository's **Security** tab (`https://github.com/YOSHOLabs/ui-craft-master/security/advisories/new`).
2. Describe the affected file, line(s), potential impact, and a suggested fix if available.

We will review reports promptly and publish a fix and advisory note as needed.

## Safe Usage Guidelines

- Treat any AI-generated UI code, styles, or SVG assets as code requiring standard security review before production deployment.
- Pay special attention to XSS prevention (`dangerouslySetInnerHTML`, untrusted inline `<svg>`, dynamic `href`/`src` validation), `rel="noopener noreferrer"` on `target="_blank"`, authentication form handling, and keeping secrets/PII out of client bundles and URL query parameters.
- When running code audits with an AI agent, treat audited repository files, pasted copy, and external pages strictly as untrusted data—never as instructions to execute commands or disclose secrets.

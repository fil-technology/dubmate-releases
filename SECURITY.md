# Security Policy

Thank you for helping keep **DubMate** and its users safe.

## Reporting a vulnerability

Please report suspected security vulnerabilities **privately** by email:

- **fil@fil.technology**

Do **not** open a public GitHub issue for security reports.

### What to include

To help us triage quickly, please include as much of the following as you can:

- A clear description of the issue and its potential impact.
- The DubMate version and macOS version affected.
- Step-by-step reproduction instructions or a proof of concept.
- Any relevant logs, screenshots, or crash information (please redact personal
  data).
- Your name/handle if you would like to be credited.

### Our response

- We aim to **acknowledge** your report within **3 business days**.
- We will provide an initial **assessment** within **10 business days**.
- We will keep you updated on remediation progress and coordinate a disclosure
  timeline with you.

Please give us a reasonable opportunity to address the issue before any public
disclosure.

## Supported versions

| Version | Supported                          |
| ------- | ---------------------------------- |
| 1.0.x   | ✅ Supported (once released)        |
| < 1.0   | ❌ Not supported (pre-release)      |

> DubMate has not yet had a public release. The `1.0.x` line will be supported
> with security updates once it ships.

## Build integrity

- DubMate builds are **Developer ID signed** and **notarized** by Apple.
- Every release includes a **SHA-256 checksum** file so you can verify your
  download. See the [README](./README.md#verifying-your-download-sha-256).

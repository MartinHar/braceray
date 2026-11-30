# Security policy

## Reporting a vulnerability

Please report security problems **privately**, not in a public issue:

1. Go to the repository's **Security** tab.
2. Click **Report a vulnerability** (GitHub private vulnerability reporting).
3. Describe the problem, the affected version and how to reproduce it (a small sample file helps,
   with anything private removed).

You will get an answer within 7 days. Once a fix is released, you will be credited in the
changelog unless you prefer not to be.

## Supported versions

Only the latest release gets security fixes.

## Good to know

- Braceray opens files read-only, makes no network requests and has no telemetry; your files
  stay on your computer.
- Release builds are **not signed** with an Apple Developer ID or a Windows code-signing
  certificate. Download Braceray only from the official
  [Releases page](https://github.com/MartinHar/braceray/releases) and check the files against
  `SHA256SUMS.txt` from the same release.

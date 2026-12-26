# Security Policy

## Supported Versions

Security updates, bug fixes, and verified builds apply only to the latest official release published under [GitHub Releases](https://github.com/fursonek/smooth/releases). Older versions and forks are not supported.

| Version | Supported |
| ------- | --------- |
| Latest release | ✅ |
| Pre-releases / nightly builds | ⚠️ Best-effort |
| Older releases | ❌ |

---

## Verifying Downloads

Pre-built binaries (`smooth.exe`) are currently **not code-signed**. Because `smooth` acts as a Windows 11 shell replacement and hooks into system-level APIs, Windows SmartScreen and heuristic antivirus scanners (such as Windows Defender) may occasionally flag the binary as suspicious or a false positive.

Before running a downloaded release, verify that it was built directly from this repository:

### 1. GitHub Build Attestation (Recommended)
Verify the provenance of the binary using the [GitHub CLI](https://cli.github.com/):

```bash
gh attestation verify smooth.exe --repo fursonek/smooth
```

A successful check confirms the binary was compiled by GitHub Actions directly from the official repository source.

### 2. SHA-256 Checksum
Compare your local file hash against the checksum published with the corresponding GitHub Release:

```bash
# Git Bash / Linux / macOS
sha256sum smooth.exe

# PowerShell
Get-FileHash smooth.exe -Algorithm SHA256
```

### 3. Build From Source
If you prefer not to run unsigned pre-built binaries, inspect the source code and compile locally with Rust:

```bash
git clone [https://github.com/fursonek/smooth.git](https://github.com/fursonek/smooth.git)
cd smooth
cargo build --release
```

The resulting executable will be located at `target/release/smooth.exe`.

---

## Expected Privileged Behavior vs. Red Flags

Because `smooth` replaces and extends core Windows shell functionality, it intentionally performs actions that static scanners and antivirus heuristics often flag.

### Expected Behavior
- **Global keyboard and mouse hooks:** Used for custom shortcuts (`Win` key, `Alt+Tab`) and the built-in color picker.
- **Clipboard access:** Used exclusively for the clipboard history feature.
- **Windows Registry & autostart entries:** Used to install, register, and optionally launch with Windows.
- **Background watchdog process:** Monitors the main process and restores the default Windows taskbar if `smooth` crashes.
- **Outbound HTTPS requests (`GET`):** Used for weather, calendar integrations, GitHub update checks, and user-configured sources.
- **Self-cleanup via `cmd.exe` on uninstall:** Used solely to delete the executable file after exit.
- **Optional config edits:** Modifies third-party tool configs (such as Claude Code's `settings.json`) only when explicitly enabled by the user.
- **Update verification:** Updates are accepted only from this repository's official releases and checked against expected file size and SHA-256 hash prior to installation.

### Unexpected Behavior (Report Immediately)
Treat any of the following as a potential security issue:
- Unprompted outbound data uploads (`POST`/`PUT`) or telemetry to unrecognized hosts.
- Attempts to access browser profiles, saved passwords, SSH keys (`~/.ssh`), or cryptocurrency wallets.
- Downloading or executing secondary binaries/scripts from outside this repository's GitHub Releases.
- Unexpected changes to system files or startup entries unrelated to `smooth`.

---

## Reporting a Vulnerability

**Please do not open a public GitHub issue for security vulnerabilities.**

Instead, report vulnerabilities privately through one of the following channels:
- **GitHub Private Vulnerability Reporting (Preferred):** Use the **Security → Report a vulnerability** tab on this repository.
- **Direct Email:** *(Add maintainer security contact email here)*

### What to Include
To help us triage and fix the issue quickly, please include:
1. The affected version tag or exact commit SHA.
2. A clear description of the vulnerability and potential impact (e.g., privilege escalation, arbitrary code execution, data exposure, supply-chain risk).
3. Step-by-step reproduction instructions or a minimal proof of concept.
4. Any suggested remediation or patch (optional).

### Response Timeline
- **Initial acknowledgment:** Within 72 hours
- **Triage and severity assessment:** Within 7 days
- **Fix and coordinated disclosure:** Released as soon as a verified patch is ready, with credit given to the reporter upon request

---

## Supply-Chain & CI/CD Hardening (Maintainer Guidelines)

To maintain trust and minimize security warnings:
- **Pin GitHub Actions:** Pin third-party actions in `.github/workflows/` to full 40-character commit SHAs rather than mutable tags (e.g., `@v4`), keeping the version tag in a comment for Dependabot/Renovate updates.
- **Publish checksums & attestations:** Automatically attach SHA-256 checksums and SLSA/GitHub build attestations to every release workflow.
- **Keep `.gitignore` strict:** Ensure `.env`, local credentials, and build artifacts remain ignored.
- **Audit dynamic operations:** Document any dynamic expression evaluation, shell execution, or OS hook code clearly so reviewers and automated scanners can verify intent.
- **Handle antivirus false positives:** When a clean release binary is flagged by Windows Defender, submit the binary for review via [Microsoft Security Intelligence](https://www.microsoft.com/en-us/wdsi/filesubmission).
- **Consider code signing:** If feasible for the project, sign release binaries (e.g., via SignPath for open-source projects or an OV/EV code-signing certificate) to eliminate SmartScreen warnings.

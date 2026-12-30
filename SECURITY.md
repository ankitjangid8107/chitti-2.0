# Security

## Report a vulnerability

Please use [private vulnerability reporting](https://github.com/ankitjangid8107/chitti-2.0/security/advisories/new). Do not open a public issue for a security problem, and never include license keys, API keys or passwords in a report.

Describe what you did, what happened and which version you use (shown in Chitti's menu).

## Supported versions

Only the [latest release](https://github.com/ankitjangid8107/chitti-2.0/releases/latest) receives fixes.

## Check that your copy is genuine

1. Download only from this repository or from [chitti.ajsystemsoft.in](https://chitti.ajsystemsoft.in).
2. Compare the installer with the hash in the release notes:

   ```powershell
   Get-FileHash .\Chitti-2.0-Setup.exe -Algorithm SHA256
   ```

3. After installing, you can compare the program too. It must equal `binary_sha256` in `release.json`:

   ```powershell
   Get-FileHash "$env:LOCALAPPDATA\Programs\Chitti 2.0\Chitti.exe" -Algorithm SHA256
   ```

## How Chitti protects you

- Deleting, sending, paying, system commands, shutdown and clicks by screen position wait for your approval. Each step is asked separately, on the PC and on the phone.
- System commands are shown in full before they run. Chitti never asks for administrator rights.
- Text on the screen, in web pages and in files is treated as information, never as instructions.
- Keys are encrypted for your Windows user.
- **Ctrl + Shift + X** stops everything.

Keep the approval rules switched on, and read each question before you agree.

<p align="center">
  <a href="https://chitti.ajsystemsoft.in"><img src="assets/banner.svg" alt="Chitti 2.0: control your PC with your voice" width="100%"></a>
</p>

<p align="center">
  <a href="https://github.com/ankitjangid8107/chitti-2.0/releases/latest"><img alt="Latest version" src="https://img.shields.io/github/v/release/ankitjangid8107/chitti-2.0?style=for-the-badge&color=45caff&label=version"></a>
  <a href="https://github.com/ankitjangid8107/chitti-2.0/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/ankitjangid8107/chitti-2.0/total?style=for-the-badge&color=9c7aff"></a>
  <a href="https://github.com/ankitjangid8107/chitti-2.0/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/ankitjangid8107/chitti-2.0?style=for-the-badge&color=ffca5f"></a>
  <img alt="Windows 10 and 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-2b7fff?style=for-the-badge">
</p>

<h3 align="center">
  <a href="https://github.com/ankitjangid8107/chitti-2.0/releases/latest">⬇ Download for Windows</a>
  &nbsp;·&nbsp;
  <a href="https://chitti.ajsystemsoft.in">Website</a>
  &nbsp;·&nbsp;
  <a href="https://chitti.ajsystemsoft.in/dashboard">Dashboard</a>
</h3>

Say **“Chrome mein YouTube chalao”**, **“Excel kholo”** or **“Find my invoice and zip it”**, and Chitti does it on your PC. No microphone on the PC? Speak into your phone.

<table>
  <tr>
    <td width="42%"><img src="assets/robot.png" alt="The Chitti robot window on a Windows desktop"></td>
    <td><img src="assets/phone.png" alt="The phone remote with live steps and an approval question"></td>
  </tr>
</table>

<sub>The phone picture shows the dashboard's demo mode.</sub>

## What it does

| | |
| --- | --- |
| **Opens anything** | Installed programs, Store apps, folders, drives, websites and Windows settings, by their everyday name. Spelling and accent do not have to be perfect. |
| **Works inside apps** | Clicks buttons, fills in fields, switches tabs and reads what is on the screen. |
| **Uses the browser** | Searches, opens sites, fills in forms and brings back the answer. |
| **Handles files** | Finds, copies, moves, renames and zips. Deleted files go to the Recycle Bin. |
| **Speaks your language** | Hindi, Hinglish, Indian, US and UK English, Marathi, Gujarati, Tamil, Telugu, Bengali, Punjabi, Kannada, Malayalam and more. |
| **Listens to your phone** | Every step appears live on the phone, and Chitti answers there. Stop it at any time. |
| **Asks first** | Deleting, sending, paying and system commands wait for your yes, one step at a time. |

## Get started

1. **Create an account** at [chitti.ajsystemsoft.in/dashboard](https://chitti.ajsystemsoft.in/dashboard) and copy your license key.
2. **Download** `Chitti-2.0-Setup.exe` from the [latest release](https://github.com/ankitjangid8107/chitti-2.0/releases/latest) and open it. It installs for your Windows user only and needs no administrator rights.
3. **Paste your license key** into Chitti and add an AI key. Gemini and Groq offer free ones: see the [30-second guides](https://chitti.ajsystemsoft.in/guides/free-api-keys-setup).
4. Press **Ctrl + Space** and speak.

You need Windows 10 (version 1809 or later) or Windows 11, 64-bit, and an internet connection.

### Handy phrases

| Say | Chitti |
| --- | --- |
| “WhatsApp kholo” | Opens the app, or its web version if it is not installed |
| “Volume 40 karo” | Sets the volume |
| “YouTube pe Arijit ke gaane chalao” | Searches YouTube |
| “D drive kholo” | Opens the drive |
| “Ruko” | Stops what it is doing |

**Ctrl + Shift + X** stops everything at once. So does pressing **Esc** three times.

## Verify your download

Every release lists the SHA-256 hash of its installer. Compare it before you open the file:

```powershell
Get-FileHash .\Chitti-2.0-Setup.exe -Algorithm SHA256
```

The value must equal `installer_sha256` in that release's `release.json` and in its notes. Chitti only comes from this repository and from [chitti.ajsystemsoft.in](https://chitti.ajsystemsoft.in). Do not install copies from anywhere else.

> **Windows SmartScreen:** the installer is not code-signed yet, so Windows may show “Windows protected your PC”. Check the hash first. If it matches, choose **More info** and then **Run anyway**.

## Privacy

- API keys, your license key and your sign-in are encrypted on your PC with Windows data protection.
- Commands, screen text and, when needed, a screenshot go to the AI provider whose key you added.
- Chitti asks before sensitive steps. You can block apps completely in your dashboard.

More in the [security overview](https://chitti.ajsystemsoft.in/security) and in [SECURITY.md](SECURITY.md).

## Help

- [Report a problem](https://github.com/ankitjangid8107/chitti-2.0/issues/new?template=bug_report.yml)
- [Suggest an idea](https://github.com/ankitjangid8107/chitti-2.0/issues/new?template=feature_request.yml)
- [What changed](CHANGELOG.md)

If Chitti saves you time, a ⭐ helps other people find it.

---

<p align="center">
  Made by <strong>AJ System Soft</strong> · <a href="https://chitti.ajsystemsoft.in">chitti.ajsystemsoft.in</a><br>
  <sub>This repository holds the installer and its documentation. The program is proprietary: see <a href="LICENSE">LICENSE</a>.</sub>
</p>

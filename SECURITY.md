# Security

## Report a security problem

Write to [support@rondell.app](mailto:support@rondell.app) with "Security" in the subject. Please don't open a public issue. Tell us what you found, how to repeat it and which version you have.

## Check your download

Get Rondell only from [rondell.app](https://rondell.app/download) or the [Releases page](https://github.com/rondell-app/rondell/releases) here. To check the installer, run this in PowerShell in the folder you saved it to:

```powershell
Get-FileHash .\RondellApp-win-Setup.exe
```

The result must match the SHA-256 for that version:

| Version | SHA-256 of `RondellApp-win-Setup.exe` |
|---|---|
| 1.0.2 | `fd9bb0bcf330e061b8f7ead9df33761284420893f250bc8a13e06f66c742f607` |
| 1.0.1 | `5dc6e4c08e9571f25f0cce0e1741b8c8421b5747eee8fa0751042e29e48b13cd` |

Capital and small letters don't matter. The same value is on the [release notes page](https://rondell.app/releases).

## How Rondell protects you

- The installer and every update are signed. Rondell installs an update only if it is signed by us.
- Saved API keys are encrypted for your Windows user, and left out when you export settings.
- The log on your PC never holds your prompts, your selections or your keys.
- A crash report is sent only if you say yes, each time.

What Rondell sends, and to whom, is on the [privacy page](https://rondell.app/privacy).

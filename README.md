# Twine Code

Twine Code is a desktop app for building software with AI. Use your Claude or ChatGPT plan, an API key, or a model running on your own computer (Ollama or LM Studio). It works in a project folder on your computer, shows every change it makes, and lets you undo them.

## Download

Get the newest version from the [latest release](https://github.com/TrenchCodes/myproduct-releases/releases/latest).

**Windows 10 or 11 (64-bit)**

- [Twine-Code-Setup.exe](https://github.com/TrenchCodes/myproduct-releases/releases/latest/download/Twine-Code-Setup.exe): a small setup (under 100 KB). It downloads the full app, checks it against the published SHA-256 checksum, then installs it.
- [Twine-Code-Windows-x64.exe](https://github.com/TrenchCodes/myproduct-releases/releases/latest/download/Twine-Code-Windows-x64.exe): the full offline installer (about 500 MB), for machines without a steady connection.

**Mac with Apple silicon (M1 or newer):** [Twine-Code-Mac-Apple-Silicon.dmg](https://github.com/TrenchCodes/myproduct-releases/releases/latest/download/Twine-Code-Mac-Apple-Silicon.dmg). Open it and drag Twine Code into Applications. It isn't signed by Apple yet, so the first time, open System Settings, Privacy & Security, and choose Open Anyway.

**Linux (64-bit):** [Twine-Code-Linux-x86_64.AppImage](https://github.com/TrenchCodes/myproduct-releases/releases/latest/download/Twine-Code-Linux-x86_64.AppImage) runs on any distribution; [Twine-Code-Linux-amd64.deb](https://github.com/TrenchCodes/myproduct-releases/releases/latest/download/Twine-Code-Linux-amd64.deb) is for Ubuntu and Debian; [Twine-Code-Linux-x86_64.rpm](https://github.com/TrenchCodes/myproduct-releases/releases/latest/download/Twine-Code-Linux-x86_64.rpm) is for Fedora and openSUSE.

**Android:** [twine-code-android.apk](https://github.com/TrenchCodes/myproduct-releases/releases/download/android/twine-code-android.apk). It works with Twine Code on your computer: click **Connect a device** at the bottom of its sidebar, then scan the code with the app. Android asks you to allow installing apps from your browser the first time. The app tells you when a newer version is out.

### Before you run it

The installers aren't code-signed yet, so Windows SmartScreen may say "Windows protected your PC" and show the publisher as unknown. Choose **More info**, then **Run anyway**. To check that a file is the one published here, compare its checksum with `SHA256SUMS.txt` in the release:

```powershell
Get-FileHash .\Twine-Code-Windows-x64.exe -Algorithm SHA256
```

The other files in a release (`latest.yml`, `latest-mac.yml`, `latest-linux.yml`, the `.blockmap` files and the Mac `.zip`) are what installed copies of Twine Code use to update themselves. You don't need to download them.

Install [Git for Windows](https://git-scm.com/download/win) too. Twine Code keeps a history of each change through Git, which is what lets you review and undo the AI's edits. Without Git it still works, but undo is limited.

## Your first five minutes

1. Open Twine Code. The setup guide lists the ways to connect an AI: your Claude plan, your ChatGPT plan, local models, or another provider with an API key. Pick one.
2. Open a project folder, or start in the Default Project Twine Code makes for you.
3. Ask something small, for example: "Explain this project and suggest one test I can run."
4. When it changes files, open the changes view to see each edit. Undo puts a file back.

## Keeping your accounts safe

Some AI companies suspend accounts when their subscription sign-in is used outside their own apps. Twine Code connects only in the ways each company allows (checked December 2026):

| Provider | Works in Twine Code | Gets accounts suspended |
| --- | --- | --- |
| Claude | Your Claude plan through Claude Code, which Twine Code runs for you. An API key. | Using a Claude plan sign-in token in other apps. |
| ChatGPT | Sign in with ChatGPT. An API key. | Sharing one plan between people. |
| Gemini | An API key from Google AI Studio, or Vertex AI. | Using a Gemini CLI or Antigravity sign-in in other apps. |
| GitHub Copilot | Sign in with GitHub. | Sharing one Copilot account between people. |
| Grok | SuperGrok sign-in. An API key. | Sharing one plan between people. |

Twine Code won't load add-ons that reuse Gemini, Antigravity or Claude plan sign-ins, and won't accept those sign-in tokens pasted as an API key. When a provider says to slow down, it waits as long as asked, and it doesn't retry when a provider refuses a request. Use one account per provider and keep it to yourself.

## Updates

Installed apps check this page for updates, download them in the background and ask before restarting.

## If something goes wrong

- **Report a problem:** [open an issue](https://github.com/TrenchCodes/myproduct-releases/issues) with what you did, what happened and your version (Settings, About).
- **Logs:** Settings, Maintenance, Export logs saves a zip you can attach to an issue.
- **The app won't start after an update:** download the full installer above and run it again. Your chats and settings are kept.

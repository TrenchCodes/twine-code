# StackForge

StackForge is a desktop app for building software with AI. Use your Claude or ChatGPT plan, an API key, or a model running on your own computer (Ollama or LM Studio). It works in a project folder on your computer, shows every change it makes, and lets you undo them.

## Download

Get the newest version from the [latest release](https://github.com/TrenchCodes/myproduct-releases/releases/latest).

**Windows 10 or 11 (64-bit)**

- [StackForge-Setup.exe](https://github.com/TrenchCodes/myproduct-releases/releases/latest/download/StackForge-Setup.exe): a small setup (under 100 KB). It downloads the full app, checks it against the published SHA-256 checksum, then installs it.
- [stackforge-desktop-win-x64.exe](https://github.com/TrenchCodes/myproduct-releases/releases/latest/download/stackforge-desktop-win-x64.exe): the full offline installer (about 500 MB), for machines without a steady connection.

**Linux (64-bit):** AppImage, .deb or .rpm from the same release.

**Android:** [stackforge-android.apk](https://github.com/TrenchCodes/myproduct-releases/releases/download/android/stackforge-android.apk). It works with StackForge on your computer: click **Connect a device** at the bottom of its sidebar, then scan the code with the app. Android asks you to allow installing apps from your browser the first time. The app tells you when a newer version is out.

### Before you run it

The installers aren't code-signed yet, so Windows SmartScreen may say "Windows protected your PC" and show the publisher as unknown. Choose **More info**, then **Run anyway**. To check that a file is the one published here, compare its checksum with `SHA256SUMS-Windows.txt`, `SHA256SUMS-Linux.txt` or `SHA256SUMS-Android.txt` in the release:

```powershell
Get-FileHash .\stackforge-desktop-win-x64.exe -Algorithm SHA256
```

Install [Git for Windows](https://git-scm.com/download/win) too. StackForge keeps a history of each change through Git, which is what lets you review and undo the AI's edits. Without Git it still works, but undo is limited.

## Your first five minutes

1. Open StackForge. The setup guide lists the ways to connect an AI: your Claude plan, your ChatGPT plan, local models, or another provider with an API key. Pick one.
2. Open a project folder, or start in the Default Project StackForge makes for you.
3. Ask something small, for example: "Explain this project and suggest one test I can run."
4. When it changes files, open the changes view to see each edit. Undo puts a file back.

## Updates

Installed apps check this page for updates, download them in the background and ask before restarting.

## If something goes wrong

- **Report a problem:** [open an issue](https://github.com/TrenchCodes/myproduct-releases/issues) with what you did, what happened and your version (Settings, About).
- **Logs:** Settings, Maintenance, Export logs saves a zip you can attach to an issue.
- **The app won't start after an update:** download the full installer above and run it again. Your chats and settings are kept.

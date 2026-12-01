# Gellius

*Formerly Cortive.*

**Save what you read. Find it again by what it meant.**

Gellius is a private knowledge base for your Mac or Windows PC. It keeps the pages, passages, PDFs, screenshots, documents, voice memos and clipboard snippets you choose to save, and finds them again by meaning, with an on-device model. Everything stays on your computer: no account, no cloud, no telemetry.

This repository holds Gellius's downloads and release notes. Gellius is free during the public beta.

## Install on a Mac

<a href="https://github.com/KadenDevAi/cortive-releases/releases/latest/download/Gellius.dmg"><img src="docs/download-button.png" alt="Download Gellius for Mac" width="374"></a>

Needs an Apple silicon Mac (M1 or later) with macOS 14 Sonoma or later.

1. **Open the download** and drag Gellius into Applications.
2. **Open Gellius.** The first time, macOS says it can't check Gellius for malware and doesn't open it. That's expected: the beta isn't signed with a paid Apple Developer account yet. Click **Done**, not Move to Trash.

   <img src="docs/not-opened.png" alt="macOS popup: Gellius Not Opened. Apple could not verify Gellius is free of malware. Buttons: Move to Trash, Done" width="254">

3. **Open System Settings → Privacy & Security**, scroll to **Security** at the very bottom and click **Open Anyway** next to Gellius. Confirm, then use your Mac password or Touch ID. You only do this once.

   <img src="docs/open-anyway.png" alt="System Settings, Privacy &amp; Security, Security section: &quot;Gellius was blocked to protect your Mac&quot; with an Open Anyway button" width="474">

4. **Add the Chrome extension** from the [Chrome Web Store](https://chromewebstore.google.com/detail/cortive/aebpbfkdpggpnigojbnhkcnemngjifia). It saves pages, passages and links with a right-click or a keyboard shortcut, and lets you search Gellius from any tab. If another browser is already connected to Gellius, approve the new one in Gellius's **Settings**.

On first launch Gellius downloads its on-device search files (about 865 MB, from Hugging Face) and asks for Screen Recording, which it uses only when you take a screenshot capture.

<details>
<summary><b>Comfortable with Terminal?</b> Install with one line and skip steps 1–3.</summary>

```bash
curl -fsSL https://raw.githubusercontent.com/KadenDevAi/cortive-releases/main/install.sh | bash
```

It downloads the latest release from this page, checks it against its SHA-256 checksum, puts Gellius in Applications and opens it. [Read the script](install.sh) first if you like; it's short.

</details>

## Install on Windows

Needs 64-bit Windows 10 or 11.

1. **Download** `Gellius_<version>_x64-setup.exe` from the [latest release](https://github.com/KadenDevAi/cortive-releases/releases/latest) and open it.
2. **Windows SmartScreen warns you** ("Windows protected your PC"), because the beta installer isn't code-signed yet. Click **More info**, then **Run anyway**.
3. **Agree to the terms.** The installer shows Gellius's terms of use, which include Microsoft's licence for the WebView2 component Gellius brings with it.
4. **Choose Yes when Windows asks for permission.** Gellius uses it for one thing: a Windows Firewall rule that keeps its own copy of WebView2 (the part that draws its windows) off the internet. See [PRIVACY.md](PRIVACY.md#on-windows-the-part-of-windows-that-draws-cortives-windows).
5. **Add the Chrome extension** from the [Chrome Web Store](https://chromewebstore.google.com/detail/cortive/aebpbfkdpggpnigojbnhkcnemngjifia), the same one as on a Mac.

On first launch Gellius downloads its on-device search files (about 865 MB, from Hugging Face). To see previews of iPhone (HEIC) photos, install Microsoft's free HEIF Image Extensions and HEVC Video Extensions. Updates arrive inside Gellius, like on a Mac.

## Use Gellius as your AI agent's memory

The [Gellius memory plugin for Hermes Agent](https://github.com/KadenDevAi/hermes-gellius) lets Hermes recall what you saved, read-only, with meaning search while Gellius is running (on Windows, Hermes needs Windows 11):

```bash
hermes plugins install KadenDevAi/hermes-gellius
hermes config set memory.provider gellius
```

## Privacy

[PRIVACY.md](PRIVACY.md) lists every connection Gellius makes. In short: the one-time search-files download, an optional update check against this repository, and nothing else. On Windows, Windows' own Microsoft sign-in service also contacts Microsoft once when Gellius starts, which Gellius can't stop; PRIVACY.md explains it. Your library never leaves your computer.

## Feedback

Report problems in [Issues](https://github.com/KadenDevAi/cortive-releases/issues), or use **Report a Problem** in Gellius (Settings → Help), which drafts an email to cortiveai@gmail.com.

© 2026 Kaden Desmarais. Gellius is free to use during the beta; the app's source code is not public.

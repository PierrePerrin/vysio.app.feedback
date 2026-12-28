<div align="center">

  <img src="assets/vysio-icon.png" alt="Vysio app icon" width="128" />

  # Vysio — Feedback, bugs and ideas

  **Vysio is a developer browser for iPhone and iPad.** This is where you report what's broken and say what's missing.

  [![App Store](https://img.shields.io/badge/App%20Store-Download-0A84FF?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/app/id6755116840)
  [![Website](https://img.shields.io/badge/Website-vysio.app-111827?style=for-the-badge&logo=safari&logoColor=white)](https://vysio.app)
  [![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](./LICENSE)
  [![X](https://img.shields.io/badge/X-%40vysio__app-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/vysio_app)

  <br />

  [🐛 Report a bug](https://github.com/PierrePerrin/vysio.app.feedback/issues/new?template=bug_report.yml) • [✨ Suggest a feature](https://github.com/PierrePerrin/vysio.app.feedback/discussions/new?category=ideas) • [💬 Ask a question](https://github.com/PierrePerrin/vysio.app.feedback/discussions) • [📝 What's new](https://vysio.app/en/changelog)

  <br />

  <img src="assets/vysio-web-inspector.webp" alt="Vysio's Web Inspector under a web page, on an iPad and an iPhone" width="90%" />

</div>

---

## 🛠️ How to share feedback

- 🐛 **Something is broken** → [open a bug report](https://github.com/PierrePerrin/vysio.app.feedback/issues/new?template=bug_report.yml). Only one field is required.
- ✨ **An idea** → [start a discussion in Ideas](https://github.com/PierrePerrin/vysio.app.feedback/discussions/new?category=ideas).
- 💬 **A question, or anything else** → [Discussions](https://github.com/PierrePerrin/vysio.app.feedback/discussions).
- 📱 **From the app** → **Settings › Help & Feedback › Send Feedback**.
- 🔐 **A security problem** → [write to us privately](./SECURITY.md).

> [!NOTE]
> Messages sent from the app are published here as public issues, with your rating, your app version, your language and "iPhone" or "iPad". They don't carry your name or e-mail address, so we can't write back to you. If you'd like an answer, post here with your GitHub account, or choose **Write an Email** on the same screen. In both cases, leave out passwords, private addresses and anything personal.

---

## 💡 What Vysio does

Vysio runs on iPhone and iPad, with iOS or iPadOS 18.6 or later.

- 🌐 **A full browser**: tabs, private tabs, Reader, downloads, bookmarks and history synced through iCloud. It can be your default browser.
- 🔎 **Web Inspector** *(Pro)*: the page's DOM, live CSS, console and network requests, on the iPad or iPhone itself.
- 🤖 **Agent**: ask about the page you're reading, your tabs, your history or an error in a terminal. Free with Apple Intelligence on supported devices. With Pro, use your own key (Claude, OpenAI, Gemini, OpenRouter, Mistral, Grok or DeepSeek) or your own server, such as Ollama or LM Studio, and let it use websites and change the page in front of you.
- 🐙 **GitHub Codespaces**: create, start, stop and open them from a native dashboard.
- 🔗 **Your own server** *(Pro)*: open `code-server` or another web IDE like an app, with VS Code's shortcuts.
- ⌨️ **SSH terminals**: type an `ssh` command in the address bar, and the terminal opens in a tab. Run Claude Code there, and the tab shows whether it's working, waiting for you or finished. Paste or drop a photo or a file to send it to your server.

The free version includes one GitHub Codespace and one saved SSH server. **Vysio Pro** adds the features marked above, more Codespaces and servers, several windows on iPad, a Face ID lock for each workspace, Shortcuts and Keep Awake.

<div align="center">
  <img src="assets/vysio-remote-ide.webp" alt="VS Code in a Vysio tab on iPad" width="45%" />
  <img src="assets/vysio-ssh-terminal.webp" alt="An SSH terminal in a Vysio tab on iPad" width="45%" />
</div>

---

## ❓ Common questions

<details>
<summary><b>How do I connect my own code-server?</b></summary>

`code-server` is an open-source project by Coder that runs VS Code on your own machine and shows it in a browser. It isn't a Microsoft service. The [templates repository](https://github.com/PierrePerrin/vysio.app.templates#which-code-server) explains how it differs from Microsoft's offerings, and has setups ready to start with Docker.

1. Serve it over **HTTPS with a trusted certificate**. The [Tailscale template](https://github.com/PierrePerrin/vysio.app.templates/tree/main/templates/02-tailscale-mesh) does it without opening a port.
2. In Vysio, go to **Settings › Accounts › Add Account › Custom Server** and enter the full address, for example `https://code.example.com`.
3. Sign in with your server's own password or login.

Custom servers are part of Vysio Pro.

</details>

<details>
<summary><b>My code-server opens on a blank screen</b></summary>

This is usually the connection, not the editor. iPadOS and iOS can block VS Code's live connection when the server is on plain `http://`, or when its certificate isn't trusted.

- Use an `https://` address with a trusted certificate (Let's Encrypt, or Tailscale's HTTPS certificates).
- With Tailscale, use the full `https://….ts.net` name, not the `100.x.y.z` address.
- Since Vysio 1.6, a local or Tailscale address typed on its own, like `nas.local:8080`, opens over `http://`. That's fine for a web page, but the editor's clipboard and some extensions need HTTPS.
- Still blank? [Open a bug report](https://github.com/PierrePerrin/vysio.app.feedback/issues/new?template=bug_report.yml) and say how the server is reached.

</details>

<details>
<summary><b>Which keyboard shortcuts reach VS Code?</b></summary>

In Codespaces, on your own server, and on `vscode.dev` and `github.dev`, VS Code gets its own shortcuts: `Cmd+P`, `Cmd+Shift+P`, `Cmd+W`, `Cmd+N` and the rest. In a normal web tab, `Cmd+W` closes the tab, like in any browser. Hold `Cmd` to see Vysio's shortcuts.

If typing or pasting stops working in the editor, press `Ctrl+Cmd+K` (**Restore Typing**) instead of reloading.

</details>

<details>
<summary><b>How do I hide the toolbar?</b></summary>

On iPad, press `Ctrl+Cmd+S`, and again to bring it back. Without a keyboard, swipe up with three fingers to hide it, and down to show it.

</details>

<details>
<summary><b>My Codespace doesn't load, or disconnects</b></summary>

- Check that your GitHub account, and your organization's policies, allow Codespaces.
- If a repository's Codespaces are missing, sign out and back in from **Settings › Accounts**.
- GitHub stops idle Codespaces after 30 minutes by default. You can change that in your GitHub settings.
- iPadOS pauses apps in the background after a while, and the editor then has to reconnect. Keep Awake (Pro) keeps the screen on while a workspace is open.

</details>

<details>
<summary><b>What happens to my GitHub token?</b></summary>

It stays in the Apple Keychain on your device. When you sign in, Vysio's server finishes the exchange with GitHub and hands the token back without storing it. After that, your device talks to GitHub directly. More in the [privacy policy](https://vysio.app/en/privacy).

</details>

---

## 📚 Guides

- [GitHub Codespaces on iPad](./blog/en/github-codespaces-ipad-guide.md)
- [Magic Keyboard and Codespaces setup](./blog/en/magic-keyboard-ipad-codespaces-setup.md)
- [Introducing Vysio](./blog/en/introducing-vysio.md)
- [Why we built Vysio](./blog/en/why-we-built-vysio.md)

These four are also in French, in [`blog/fr/`](./blog/fr). All the articles are on [vysio.app](https://vysio.app/en/blog).

---

## 🤝 Before you post

Please read [CONTRIBUTING.md](./CONTRIBUTING.md), and be kind to each other.

## 📄 License

The content of this repository is under the [MIT License](./LICENSE).

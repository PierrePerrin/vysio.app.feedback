---
title: "Introducing Vysio: The Developer Browser for iPad"
date: "2026-06-21"
updated: "2026-12-27"
description: "A practical look at the browser built for developers on iPad, with desktop-style navigation, an omnibar, Web Inspector, and remote workspaces."
author: "Pierre Perrin"
readTime: "4 min read"
---

> Read this article on the Vysio website: [vysio.app/en/blog/introducing-vysio](https://vysio.app/en/blog/introducing-vysio). This is a copy of it.

> **Update:** Vysio now also runs on iPhone, and bookmarks and history sync between your devices through iCloud.

I kept trying to make the iPad work as a real coding machine. The hardware was never the problem: an M-series iPad, a good screen, a Magic Keyboard, and a cellular connection are more than enough when the actual compute runs somewhere else.

The web already contains much of a developer's workspace: documentation, dashboards, local tools, preview servers, GitHub Codespaces, and self-hosted `code-server` instances. On iPad, the missing piece was a browser designed around that work rather than around casual browsing.

That is the gap **Vysio** is meant to close.

## Where Safari Gets in the Way

You can open `github.dev` or a `code-server` URL in Safari and get a familiar VS Code interface. The issue is not whether it loads. The issue is whether the iPad keeps behaving like a development machine after that.

### 1. Keyboard Shortcut Conflicts
The first problem is muscle memory. If you try to close an editor tab in VS Code with `Cmd + W`, Safari closes the browser tab. If you press `Cmd + P` to open the file picker, Safari opens the print dialog.

Those are not edge cases. They are shortcuts developers hit all day.

### 2. Screen Sleep and Connection Drops
Cloud containers need a steady connection. If the iPad display sleeps during a build or test run, Safari can lose the WebSocket connection. When you come back, you are waiting for the editor to reconnect instead of reading the result.

### 3. Credential Storage
To manage Codespaces properly, an app needs to hold GitHub OAuth credentials somewhere. Browser storage is not ideal for that job, and it can also be cleared by iOS under some conditions. The result is familiar: another sign-in flow at the exact moment you wanted to start working.

---

## What Vysio Does Differently

Vysio is a native developer browser for iPad. It combines a familiar tabbed browser, desktop-style navigation, an omnibar for URLs and commands, and a built-in Web Inspector. Remote VS Code and Codespaces remain first-class workflows, without sending your work through an extra backend.

### Browse, Inspect, and Run Commands
Open documentation, dashboards, local development servers, or any site in regular browser tabs. When a page needs investigation, the built-in Web Inspector gives you DOM inspection, live CSS editing, a console, network details, and keyboard-friendly navigation without leaving Vysio. The omnibar keeps navigation and developer commands in one place.

### Native Keyboard Passthrough
Vysio configures its WebKit layer so common editor shortcuts reach the remote workspace. Commands like `Cmd + W`, `Cmd + N`, `Cmd + Shift + P`, and `Cmd + P` pass through to VS Code instead of being handled as browser commands. This works in every workspace tab: GitHub Codespaces, custom workspaces such as `code-server`, `vscode.dev`, and `github.dev`.

### Screen Wake Lock
When a workspace is open, Vysio keeps the iPad awake. Long builds and test runs are much less likely to be interrupted by the device going idle. Screen wake lock is part of Vysio Pro.

### Tokens in Keychain
GitHub OAuth tokens are stored in the Apple Keychain, protected by Face ID, Touch ID, or your iPad passcode. Vysio's server only completes the GitHub sign-in and never stores your token; after that, Vysio talks to the GitHub API directly from your device.

## Remote Workspaces, When You Need Them
GitHub Codespaces, self-hosted `code-server` workspaces, `vscode.dev`, and `github.dev` sit alongside ordinary web tabs instead of defining the whole app. Open a workspace when it is time to code, inspect the page it produces, and arrange tabs or windows with Stage Manager or an external display.

---

## Getting Started

Vysio is now available on the App Store. If you want to try a browser shaped around developer workflows on iPad, [download Vysio](https://apps.apple.com/app/id6755116840) for iPhone or iPad.

---
title: "Why We Built Vysio: A Developer Browser for iPad"
date: "2026-06-14"
description: "The story behind Vysio: why developer work on iPad kept almost working, and why we built a browser with inspection, commands, and remote workspaces."
author: "Pierre Perrin"
readTime: "5 min read"
---

> Read this article on the Vysio website: [vysio.app/en/blog/why-we-built-vysio](https://vysio.app/en/blog/why-we-built-vysio). This is a copy of it.

> **Update:** Vysio is now a developer browser for iPhone and iPad, with a built-in Web Inspector alongside its remote IDE support. [Read why Vysio is becoming a developer browser](https://vysio.app/en/blog/why-vysio-is-becoming-a-developer-browser).

There is a specific kind of frustration that only developers know: when the right tool almost exists.

For the past two years, I have been trying to make iPad my primary development device. Not because it is fashionable. Because an iPad Pro with an M4 chip, a cellular connection, and a Magic Keyboard is genuinely the best portable computer I have ever owned. It is light, silent, has an excellent screen, and lasts all day on battery.

The hardware was ready. The software was not.

## The Setup That Should Have Worked

GitHub Codespaces should have solved it. The power of your development environment was no longer tied to the device in your hands. A VS Code instance in the cloud, full terminal access, persistent storage — all of it accessible from any browser, on any device.

"Any device" — including iPad.

So I tried it. I opened `github.dev` in Safari. It loaded. It looked right. And then I started actually writing code.

Within five minutes, I had:
- Triggered a Safari print dialog trying to open a file with `Cmd + P`
- Accidentally closed my browser tab trying to close an editor tab with `Cmd + W`
- Lost my Codespace connection when the iPad screen dimmed during a long build

The third issue was the most demoralizing. The build was almost done. I looked away for thirty seconds. When I came back, the WebSocket was dead and I had to trigger the build again.

## What We Tried First

The obvious first step was to look for an existing app. Something purpose-built for coding in Codespaces from iPad.

There was nothing. Not quite.

There were SSH clients, which solve a different problem. There were general-purpose editors. There were experiments and shortcuts shared on Reddit. I could not find something that treated the iPad as a serious client for the tools I already used: Codespaces, VS Code, hardware keyboard shortcuts, and secure GitHub authentication.

So we built it.

## The Decisions That Shaped Vysio

**Your tokens stay on your iPad.**

The first design decision was the most important: Vysio would never store your GitHub tokens on a server we control. Your OAuth token lives in the Apple Keychain on your device, and you can lock a workspace behind Face ID. Our server only completes the GitHub sign-in and hands the token straight back; after that, every GitHub request goes directly from your iPad. The optional AI omnibar, added later, uses a small Vysio service that never receives your code or tokens.

This was not a feature. It was a constraint we imposed on ourselves before writing a single line of code.

**A browser configured for developers, not just consumers.**

The second decision was technical. We did not want a thin wrapper that just opens a URL. We built a real browser shell with tabs, desktop-style navigation, an omnibar for URLs and commands, and a built-in Web Inspector. Its `WKWebView` layer is still configured so editor shortcuts reach remote workspaces instead of being swallowed by Safari-style commands.

**Screen awake, connection alive.**

We implemented a screen wake lock so Vysio keeps your iPad display on while a workspace is open. Long compilations and long test runs no longer depend on you tapping the screen every few minutes.

**Remote workspaces as a first-class browser workflow.**

The Codespaces management experience — listing your workspaces, seeing their state, starting and stopping them — happens in a native SwiftUI interface. But Codespaces are one part of Vysio: documentation, dashboards, preview servers, and the pages you are building live in the same developer-focused browser.

## What Vysio Became

Vysio began with a focused question: how can remote development environments feel native on iPad? Solving it exposed a broader need. Developers also need to browse documentation, open local tools, inspect pages, edit CSS, watch network requests, and run commands without switching among unrelated apps.

Today, Vysio is a developer browser first. Its built-in Web Inspector and omnibar make everyday browsing part of the development loop, while native Codespaces management and support for remote IDEs remain important differentiators.

We are not trying to replicate a Mac. We are making the web on iPad work properly with the tools developers already use.

## Where We Are Now

During testing, the most useful feedback so far has been simple: once the browser stops stealing shortcuts and dropping the connection, coding on iPad starts to feel normal.

Vysio is now available on the App Store. If you want to be among the first to try it, [download Vysio free on the App Store](https://apps.apple.com/app/id6755116840).

The iPad developer experience deserved better. That is what Vysio is for.

---
title: "we-promise/sure: The personal finance app for everyone (by everyone)"
notion_id: 43754f1c-7d23-81a5-af57-d60405697236
notion_url: https://app.notion.com/p/we-promise-sure-The-personal-finance-app-for-everyone-by-everyone-43754f1c7d2381a5af57d60405697236
last_edited: 2026-12-15T18:16:00.000Z
source_url: https://github.com/we-promise/sure
tags: ["English", "Español", "Others", "Web Development", "Docker", "Self-hosted", "Finance", "Open Source", "Community", "Tool", "Service", "GitHub"]
---
![image](https://camo.githubusercontent.com/2cdca229639bcc955ff9272d32935dcfe374681940e1fb45befc6191190c895a/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f41736b2d4465657057696b692d626c7565)

![image](https://camo.githubusercontent.com/904fcb3a4a9650dd43256c73381b459d1aa02bc3a159f749e9e10fe56ac00fea/68747470733a2f2f6261646765732e736b796c696768742e696f2f7479706963616c2f733650455a534b77636b6c4c2e737667)

![image](https://raw.githubusercontent.com/dosu-ai/assets/main/dosu-badge.svg)

![image](https://github.com/we-promise/sure/actions/workflows/pipelock.yml/badge.svg)

![image](https://raw.githubusercontent.com/we-promise/sure/main/docs/screenshots/dashboard-light.webp)

[Deutsch](https://readme-i18n.com/de/we-promise/sure) | 
  [Español](https://readme-i18n.com/es/we-promise/sure) | 
  [Français](https://readme-i18n.com/fr/we-promise/sure) | 
  [日本語](https://readme-i18n.com/ja/we-promise/sure) | 
  [한국어](https://readme-i18n.com/ko/we-promise/sure) | 
  [Português](https://readme-i18n.com/pt/we-promise/sure) | 
  [Русский](https://readme-i18n.com/ru/we-promise/sure) | 
  [中文](https://readme-i18n.com/zh/we-promise/sure)

**Get
involved: **[**Discord**](https://discord.gg/36ZGBsxYEK)** • **[**Website**](https://sure.am/)** • **[**Issues**](https://github.com/we-promise/sure/issues)

Important

This repository is a community fork of the now-abandoned Maybe Finance project.

Learn more in their [final release](https://github.com/maybe-finance/maybe/releases/tag/v0.6.0) doc.

## Backstory

The [Maybe Finance](https://github.com/maybe-finance/maybe) (archived/abandoned repo) team spent most of 2021–2022 building a full-featured personal finance and wealth management app. It even included an “Ask an Advisor” feature that connected users with a real CFP/CFA — all included with your subscription.

The business end of things didn't work out, and so they stopped developing the app in mid-2023.

After spending nearly $1 million on development (employees, contractors, data providers, infra, etc.), the team open-sourced the app. Their goal was to let users self-host it for free — and eventually launch a hosted version for a small fee.

They actually did launch that hosted version … briefly.

That also didn’t work out — at least not as a sustainable B2C business — so now here we are: hosting a community-maintained fork to keep the codebase alive and see where this can go next.

Join us!

## Hosting Sure

Sure is a fully working personal finance app that can be [self hosted with Docker](https://github.com/we-promise/sure/blob/main/docs/hosting/docker.md).
Sure can be accessed from a browser, the macOS desktop app, the mobile app, API
clients, and LLM agents. See [Sure Clients](https://github.com/we-promise/sure/blob/main/docs/clients.md) for an overview.

## Forking and Attribution

This repo is a community fork of the archived Maybe Finance repo.
You’re free to fork it under the AGPLv3 license — but we’d love it if you stuck around and contributed here instead.

To stay compliant and avoid trademark issues:

- Be sure to include the original [AGPLv3 license](https://github.com/maybe-finance/maybe/blob/main/LICENSE) and clearly state in your README that your fork is based on Maybe Finance but is **not affiliated with or endorsed by** Maybe Finance Inc.
- "Maybe" is a trademark of Maybe Finance Inc. and therefore, use of it is NOT allowed in forked repositories (or the logo)

## Performance Issues

With data-heavy apps, inevitably, there are performance issues. We've set up a public dashboard showing the problematic requests seen on the demo site, along with the stacktraces to help debug them.

[https://www.skylight.io/app/applications/s6PEZSKwcklL/recent/6h/endpoints](https://oss.skylight.io/app/applications/s6PEZSKwcklL/recent/6h/endpoints)

Any contributions that help improve performance are very much welcome.

## Local Development Setup

**If you are trying to **_**self-host**_** the app, **[**read this guide to get started**](https://github.com/we-promise/sure/blob/main/docs/hosting/docker.md)**.**
Download the compose files from the [latest release](https://github.com/we-promise/sure/releases/latest), as the guide does. The `compose.example*.yml` files on `main` follow development and can need a newer image than the `stable` one.

The instructions below are for developers to get started with contributing to the app.

### Requirements

- See `.ruby-version` file for required Ruby version
- PostgreSQL >9.3 (latest stable version recommended)
- Redis > 5.4 (latest stable version recommended)

### Getting Started

```plain text
cd sure
cp .env.local.example .env.local
bin/setup
bin/dev
# Optionally, load demo data
rake demo_data:default
```

Visit [http://localhost:3000](http://localhost:3000/) to view the app.

If you loaded the optional demo data, log in with these credentials:

- Email: `user@example.com`
- Password: `Password1!`

For further instructions, see guides below.

### Setup Guides

- [Mac dev setup](https://github.com/we-promise/sure/wiki/Mac-Dev-Setup-Guide)
- [Linux dev setup](https://github.com/we-promise/sure/wiki/Linux-Dev-Setup-Guide)
- [Windows dev setup](https://github.com/we-promise/sure/wiki/Windows-Dev-Setup-Guide)
- Dev containers - visit [this guide](https://code.visualstudio.com/docs/devcontainers/containers)

### One-click Install

Render expects each button target branch to have a `render.yaml` at the repository root. The branch-ready Blueprint files live in `branches/<branch-name>/render.yaml` in a separate repo and can be copied to each corresponding branch root.

![image](https://camo.githubusercontent.com/a9426d0cd1675ea4f986cb19a160aace7027df09546aec27c7ed77acced59a30/68747470733a2f2f7777772e70696b61706f64732e636f6d2f7374617469632f72756e2d627574746f6e2e737667)

![image](https://camo.githubusercontent.com/90d5ac71f1e428f2270517b6edb5bc8c8b9a0f965a7914353264d3800bbb189f/68747470733a2f2f686f7374696d2e6465762f696d672f6465706c6f792d627574746f6e2e737667)

![image](https://camo.githubusercontent.com/4bf595d8fec8eb5453a16c305b99e4080ba1324ce44b786fe19dd24c427f2df2/68747470733a2f2f7765656e792e636c6f75642f6465706c6f792d6f6e2d7765656e792d636c6f75642e737667)

![image](https://camo.githubusercontent.com/2409be7617ce2f661250f887fb97e168e587741a05eb2d03f45593754767d014/68747470733a2f2f6170692e636f7265686f73742e696f2f7075626c69632f76312f617070732f737572652f62616467652f70726963653f7468656d653d6c69676874)

## License and Trademarks

Maybe and Sure are both distributed under
an [AGPLv3 license](https://github.com/we-promise/sure/blob/main/LICENSE).

- "Maybe" is a trademark of Maybe Finance, Inc.
- "Sure" is not, and refers to this community fork.

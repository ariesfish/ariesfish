# Hi, I'm Quinn

📍 Elphael
🔧 Open source agentic tooling for [pi](https://pi.dev/)
⚡ Making coding-agent work measurable — contracts, gates, evidence

![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/-Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![CUDA](https://img.shields.io/badge/-CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white)
![Electron](https://img.shields.io/badge/-Electron-47848F?style=flat-square&logo=electron&logoColor=white)
![Expo](https://img.shields.io/badge/-Expo-000020?style=flat-square&logo=expo&logoColor=white)
![Node.js](https://img.shields.io/badge/-Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Pi](https://img.shields.io/badge/-Pi_Agent-8B5CF6?style=flat-square&logo=pi-hole&logoColor=white)
![CLI](https://img.shields.io/badge/-CLI-000000?style=flat-square&logo=gnu-bash&logoColor=white)
![macOS](https://img.shields.io/badge/-macOS-000000?style=flat-square&logo=apple&logoColor=white)

I build tools for AI coding agents, mostly around the [pi coding agent](https://pi.dev). My recent work comes down to one question: how do you stop an agent from claiming a change is better without evidence? [pi-goal](https://github.com/ariesfish/pi-goal) answers it for any measurable task — test speed, bundle size, training loss — with a frozen contract, a deterministic gate, and an append-only journal of attempts. [pi-kernel-expert](https://github.com/ariesfish/pi-kernel-expert) applies the same loop to CUDA kernels, with KernelWiki knowledge and Nsight Compute evidence.

Around that loop I keep the rest of the workflow honest. [pi-dev-mode](https://github.com/ariesfish/pi-dev-mode) routes a task through scout → spec → tickets → implement → review → retro, and [pi-comment](https://github.com/ariesfish/pi-comment) hands the last assistant message to my own `$EDITOR` so I can comment inline instead of replying in chat.

The rest is tools I wanted and couldn't find: [pie](https://github.com/ariesfish/pie) puts the Pi agent on every device I use, [feedloom](https://github.com/ariesfish/feedloom) clips long-form pages into clean Markdown for my knowledge base, and [sanguo](https://github.com/ariesfish/sanguo) is a full-2D remake of a classic Three Kingdoms strategy game.

## [Pi](https://pi.dev/) Packages & Extensions &nbsp; [![pi.dev](https://img.shields.io/badge/pi.dev-packages-8B5CF6?style=flat-square)](https://pi.dev/packages/@ariesfish/pi-goal)

- 🎯 **[pi-goal](https://github.com/ariesfish/pi-goal)** - Goal protocol for pi: frame, probe, freeze the contract, then run measured attempts. Keep what passes the gate, revert what does not. `⭐ 2` [`npm`](https://www.npmjs.com/package/@ariesfish/pi-goal)
- 🧭 **[pi-dev-mode](https://github.com/ariesfish/pi-dev-mode)** - Dev-lifecycle skill stack for pi: scout, spec, tickets, implement, review, retro, with a router that picks the flow per task. `⭐ 1`
- 🧮 **[pi-kernel-expert](https://github.com/ariesfish/pi-kernel-expert)** - CUDA kernel optimization on pi-goal's frozen-contract loop: KernelWiki knowledge, Nsight Compute evidence, one candidate at a time.
- 💬 **[pi-comment](https://github.com/ariesfish/pi-comment)** - Opens the last assistant message as a Markdown blockquote in `$VISUAL`/`$EDITOR`, then loads your inline comments back into the prompt.
- 🥧 **[pie](https://github.com/ariesfish/pie)** - Cross-device app for pi: Electron desktop plus Expo mobile and web, one local daemon sharing `~/.pi/agent` with the CLI. `⭐ 1`

## Standalone Tools

- 🧵 **[feedloom](https://github.com/ariesfish/feedloom)** - Agent-native web clipper: saves articles, link lists and RSS feeds (WeChat, 知乎, 小红书, X, YouTube) as clean Markdown with local assets. `⭐ 4` [`npm`](https://www.npmjs.com/package/@ariesfish/feedloom)
- 🔍 **[ocr2md](https://github.com/ariesfish/ocr2md)** - Local OCR for images and PDFs via GLM-OCR, outputting structured results and Markdown. `⭐ 1`
- 🛰️ **[exa-search](https://github.com/ariesfish/exa-search)** - Standalone CLI for Exa MCP web search and code-context retrieval. `⭐ 1`

## Other Projects

- ⚔️ **[sanguo](https://github.com/ariesfish/sanguo)** - A full-2D remake of a classic turn-based Three Kingdoms grand strategy game: 50 cities and passes, 300 officers, zero WebGL.
- 🚚 **[shuttle](https://github.com/ariesfish/shuttle)** - Management plane and cluster agent for model-serving deployments across accelerator clusters (Go, ADR-driven).

## Activity

![GitHub Contribution Graph](https://ghchart.rshah.org/ariesfish)

## Connect

[![Email](https://img.shields.io/badge/-zzlyldy@gmail.com-8B89CC?style=flat-square&logo=gmail&logoColor=white)](mailto:zzlyldy@gmail.com)
[![GitHub](https://img.shields.io/badge/-Follow-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/ariesfish)

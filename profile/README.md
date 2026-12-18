<p align="center">
  <a href="https://innovation-w8lw.onrender.com/">
    <img src="../assets/org-banner.webp" alt="Innovation — Unofficial Open-Source Fan Ecosystem" width="100%" />
  </a>
</p>

<h1 align="center">Innovation Gift</h1>

<p align="center">
  <strong>An independent open-source fan ecosystem for <em>Innovation Ultimate</em></strong><br />
  Deterministic engine &amp; SDK · Browser tabletop client · Neural RL bots · Full 5-expansion plugin pack · Cloud multiplayer
</p>

<p align="center">
  <a href="https://innovation-w8lw.onrender.com/">
    <img src="https://img.shields.io/badge/▶_Play_Online-innovation--w8lw.onrender.com-e7c873?style=for-the-badge&labelColor=131728" alt="Play Online (Render)" />
  </a>
  <a href="https://preview-hntt--innovation-web-amplify.amplify.app/">
    <img src="https://img.shields.io/badge/▶_Alt_Host-AWS_Amplify-ff9900?style=for-the-badge&labelColor=131728" alt="Play Online (AWS Amplify)" />
  </a>
  <a href="https://github.com/innovation-gift/innovation-client">
    <img src="https://img.shields.io/badge/2–4_Players-Solo_%26_Friends-4474a8?style=for-the-badge&labelColor=131728" alt="2-4 Players" />
  </a>
  <a href="https://github.com/innovation-gift/innovation-plugins">
    <img src="https://img.shields.io/badge/6_Sets-705_Cards-3e8e68?style=for-the-badge&labelColor=131728" alt="6 Sets, 705 Cards" />
  </a>
  <a href="https://github.com/innovation-gift/innobot">
    <img src="https://img.shields.io/badge/Neural_Bot-0.54_ms_ONNX-8458a8?style=for-the-badge&labelColor=131728" alt="Neural Bot" />
  </a>
</p>

> [!NOTE]
> **Unofficial hobby project:** This organization is a personal, non-commercial hobby project and is **not affiliated in any way with Asmadi Games**, Carl Chudyk, or Board Game Arena.

---

## Play Online

Launch a 2–4 player match directly in your browser against neural and heuristic bots, or share single-use invite links to play with friends across **Base** and all five expansions (**Unseen**, **Echoes**, **Cities**, **Artifacts**, and **Figures**):

> **Play now:** [**https://innovation-w8lw.onrender.com/**](https://innovation-w8lw.onrender.com/)  
> *(Primary host on Render Free — includes neural ONNX bots; first cold request after idle may take ~30 seconds to wake.)*
>
> **Alternative host (AWS Amplify):** [**https://preview-hntt--innovation-web-amplify.amplify.app/**](https://preview-hntt--innovation-web-amplify.amplify.app/)  
> *(Hosted on AWS Amplify Gen 3 + managed PostgreSQL — heuristic bots, fast wake.)*

---

## Live Gameplay Screenshots

<p align="center">
  <a href="https://innovation-w8lw.onrender.com/">
    <img src="../assets/screenshots/table-desktop.webp" alt="Live 3-player desktop match with Base and all five expansions, separate extension decks, face-down backs, and clickable game log" width="100%" />
  </a>
</p>

| Classic _Wonder_ Menu | Seasonal Christmas Theme |
| :---: | :---: |
| ![Classic Wonder menu with layered pagoda diorama and animated characters](../assets/screenshots/menu-classic.webp) | ![Christmas theme menu with snowy alpine village and glowing tree](../assets/screenshots/menu-christmas.webp) |

| New Game Setup (Players & All 5 Expansions) | Clickable Game Log Card Details |
| :---: | :---: |
| ![New Game modal configuring 3 players and all five expansions](../assets/screenshots/new-game.webp) | ![Read-only Card Details modal opened from the live game log](../assets/screenshots/table-card-inspect.webp) |

<p align="center">
  <img src="../assets/screenshots/table-mobile.webp" alt="Responsive 390px mobile match table" width="300" />
</p>

---

## Projects in This Organization

| Preview | Project | Role & Stack |
| :---: | :--- | :--- |
| <a href="https://github.com/innovation-gift/innovation-client"><img src="../assets/banner-innovation-client.webp" alt="Innovation Client banner" width="220" /></a> | [**`innovation-client`**](https://github.com/innovation-gift/innovation-client)<br /><sub>React · TypeScript · Bun · SSE · Web Audio</sub> | **Browser tabletop client.** 2–4 player solo & friend tables, all 5 expansions, layered animated themes, clickable game log, Card Library, and responsive mobile layout. |
| <a href="https://github.com/innovation-gift/innovation"><img src="../assets/banner-innovation.webp" alt="Innovation Engine banner" width="220" /></a> | [**`innovation`**](https://github.com/innovation-gift/innovation)<br /><sub>TypeScript · Bun · Hono · SQLite</sub> | **Core engine, SDK & server.** Game-agnostic deterministic kernel (`@innovation/engine`), card-authoring SDK (`@innovation/card-sdk`), and authoritative HTTP + SSE + SQLite server (`@innovation/server`). |
| <a href="https://github.com/innovation-gift/innobot"><img src="../assets/banner-innobot.webp" alt="Innobot banner" width="220" /></a> | [**`innobot`**](https://github.com/innovation-gift/innobot)<br /><sub>TypeScript · Python · PyTorch · ONNX</sub> | **Neural RL bot & self-play harness.** Single TypeScript state encoder and PPO league pipeline producing fast CPU ONNX policies (`0.539 ms/decision`) for Base and Ultimate. |
| <a href="https://github.com/innovation-gift/innovation-plugins"><img src="../assets/banner-innovation-plugins.webp" alt="Innovation Plugins banner" width="220" /></a> | [**`innovation-plugins`**](https://github.com/innovation-gift/innovation-plugins)<br /><sub>TypeScript · Bun · `@innovation/card-sdk`</sub> | **Modular 6-set expansion pack.** Ruleset plugins for `base`, `unseen`, `echoes`, `cities`, `artifacts`, and `figures` plus the official conflict-resolution preset. |
| <a href="https://github.com/innovation-gift/innovation-online"><img src="../assets/banner-innovation-online.webp" alt="Innovation Online banner" width="220" /></a> | [**`innovation-online`**](https://github.com/innovation-gift/innovation-online)<br /><sub>Docker · Render · Neon PostgreSQL</sub> | **Cloud hosting & persistence.** Container build and deployment stack powering [Play Online](https://innovation-w8lw.onrender.com/), with PostgreSQL SQLite snapshots and anonymous completed-game replay logging. |
| <a href="https://github.com/innovation-gift/innovation-player"><img src="../assets/banner-innovation-player.webp" alt="Innovation Player banner" width="220" /></a> | [**`innovation-player`**](https://github.com/innovation-gift/innovation-player)<br /><sub>Python · `uv` · HTTP API</sub> | **CLI client & bot simulator.** Terminal play, step-by-step replay inspection, and multi-bot party simulations against the headless engine HTTP API. |

---

## Architecture Overview

```mermaid
flowchart LR
  Plugins["innovation-plugins (Base + 5 Expansions)"] --> Engine["innovation (Engine, SDK, HTTP/SSE)"]
  Engine --> Client["innovation-client (Browser Tabletop UI)"]
  Engine --> Bot["innobot (PPO Self-Play, ONNX Bot)"]
  Engine --> Player["innovation-player (CLI & Bot Simulator)"]
  Bot --> Client
  Client --> Online["innovation-online (Docker, Render, Neon)"]
  Online --> Play(("Play Online"))
```

---

## Contributing

Contributions are welcome! Read the organization-wide [**Contributing Guide**](../CONTRIBUTING.md) for step-by-step instructions on:

1. [**Adding a plugin**](../CONTRIBUTING.md#1-how-to-add-a-plugin) (`PluginModule` / `PluginPack`, determinism rules, `codeHash` syncing)
2. [**Fixing a bug in the engine**](../CONTRIBUTING.md#2-how-to-fix-a-bug-in-the-engine) (`@innovation/engine`, `@innovation/card-sdk`, `@innovation/server`)
3. [**Adding a new client**](../CONTRIBUTING.md#3-how-to-add-a-new-client) (authoritative HTTP + SSE + OpenAPI 3.1 API)
4. [**Adding or training a bot**](../CONTRIBUTING.md#4-how-to-add-a-bot-or-train-a-bot) (heuristic `Policy` / `BotChooser` and `innobot` PPO/ONNX training)

---

## Visual Identity

<p align="center">
  <img src="../assets/org-icon.webp" alt="Innovation Gift organization emblem — golden celestial astrolabe over five splayed suit cards" width="140" />
</p>

All organization icons, banners, and theme scenes in [`.github/assets/`](https://github.com/innovation-gift/.github/tree/main/assets) are **100% original fan-made artwork** created to reflect the five card colors and sweep of human ages without using any third-party artwork or trademarks.

---

## Disclaimer

**Unofficial hobby project — not affiliated with Asmadi Games.** _Innovation_ and _Innovation Ultimate_ are designed by Carl Chudyk and published by Asmadi Games. This organization and its repositories are a personal, independent, non-commercial hobby project and are **not affiliated in any way with, sponsored by, or endorsed by Asmadi Games**, Carl Chudyk, Board Game Arena, or any other rights holder. Game rules, card names, and related trademarks belong to their respective owners. No proprietary card database or official artwork is distributed in public repositories. If you hold rights to any material and want something removed, open an issue in the relevant repository and it will be taken down.

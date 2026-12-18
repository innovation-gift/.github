<p align="center">
  <a href="https://github.com/innovation-gift">
    <img src="assets/org-banner.webp" alt="Innovation Gift — Contributing Guide" width="100%" />
  </a>
</p>

<h1 align="center">Contributing to Innovation Gift</h1>

<p align="center">
  Organization-wide contributor guide for adding plugins, fixing engine bugs, building new clients, and creating or training bots.
</p>

> [!NOTE]
> **Unofficial hobby project:** This organization is a personal, non-commercial hobby project and is **not affiliated in any way with Asmadi Games**, Carl Chudyk, or Board Game Arena. Never commit proprietary card text, official artwork, `objects/` bundles, trained `models/`, or secrets.

---

## Local Workspace Layout & PR Workflow

Several repositories resolve sibling checkouts by default (`../innovation`, `../innovation-plugins`). Clone the repos you work on side by side:

```text
workspace/
├── innovation/           # @innovation/engine, @innovation/card-sdk, @innovation/server
├── innovation-plugins/   # Base + 5 expansion plugins (PluginPack)
├── innovation-client/    # React + Bun browser tabletop client
├── innobot/              # TS encoder, self-play harness, PyTorch/ONNX PPO trainer
├── innovation-player/    # Python CLI client & bot party simulator
└── innovation-online/    # Docker, Render & Neon PostgreSQL deployment stack
```

**Ground rules for every PR:**
1. Branch off the target base branch (`main` unless stacking on an active feature branch) — never commit directly to `main`.
2. Keep PRs focused, small, and backed by automated tests.
3. Keep all proprietary card databases (`objects/`), official card art, secrets, and local absolute paths out of Git.
4. Run the repository's format, lint, typecheck, and test commands before opening a PR.

---

## 1. How to Add a Plugin

Game rules, card sets, and expansions are decoupled from the engine via the typed `PluginModule` / `PluginPack` contract documented in [`innovation/docs/plugin-author-guide.md`](https://github.com/innovation-gift/innovation/blob/main/docs/plugin-author-guide.md).

### Plugin Contract

A standalone plugin package exports `createPlugin(): PluginBundle` from its built `package.json` `exports["."]` entrypoint (never raw `src/`):

```ts
import type { PluginBundle } from "@innovation/engine";

export function createPlugin(): PluginBundle {
  return {
    manifest,     // Static JSON: id, engineApi ("^0.1"), requires, zones, store, ops, actions, queries, hooks, interceptors, modifiers
    handlers,     // Record<string, HandlerFn> matching manifest handler names
    cards,        // Optional structure-only CardRecord[] (id, age, color, icons — zero prose)
    config,       // Optional default JSON config (requires configSchema)
    configSchema, // Optional JSON-Schema subset validating defaults/preset/match layers
    codeHash,     // Deterministic digest binding plugin sources + CARD_SDK_CODE_HASH
  };
}
```

A multi-plugin pack (like [`innovation-plugins`](https://github.com/innovation-gift/innovation-plugins)) exports `createPluginPack(): PluginPack` with `{ plugins, presets, defaultPlugins }`.

### Rules Every Plugin Must Follow

- **Valid IDs:** Plugin IDs must match `/^[A-Za-z][\w:-]{0,63}$/` (**no dots**). Orderable items (`hooks`, `interceptors`, `actionInterceptors`, `modifiers`) must be prefixed with `<pluginId>.`.
- **Strict determinism:** Zero module-level mutable state, zero `Math.random()`, `Date.now()`, or I/O inside handlers. Use `OpCtx.randomInt()` / `OpCtx.shuffle()` and declare persistent state in `manifest.store`.
- **Ownership boundary:** A plugin can only call `setStore()` / `setAttr()` on store entries and zones it declared. Mutate another plugin's state via its named `ops` (`ctx.op(...)`).
- **Structure-only card data:** `cards.json` stores structural fields only (`id`, `age`, `color`, `icons`, effect tags) — never printed card names or prose text.
- **Bind `codeHash`:** Use `syncPluginCodeHash()` from `@innovation/card-sdk/tooling` so handler or SDK edits rotate `ruleset.hash`.

### Step-by-Step: Add a Plugin to `innovation-plugins`

1. Build the sibling engine first:
   ```sh
   cd ../innovation && bun install && bun run build
   ```
2. Create a workspace package under `innovation-plugins/packages/<your-plugin>/` (mirroring `packages/base/` or an expansion package) exporting `createPlugin(): PluginBundle`.
3. Register the plugin in `innovation-plugins/src/index.ts`, add its dependency and `hash:<your-plugin>` script in `innovation-plugins/package.json`, and add any conflict-resolution ordering rules to `presets/official.json`.
4. Add unit and interaction tests covering your new zones, ops, actions, and edge cases.
5. Update code hashes, build, and verify:
   ```sh
   bun install
   bun run hash:all
   bun run hash:check
   bun run build
   bun run typecheck
   CATALOG_OPTIONAL=1 bun test
   ```
6. Smoke-test it live against `@innovation/server`:
   ```sh
   # Load a full pack
   PLUGIN_PACK=../innovation-plugins PORT=3000 bun run ../innovation/packages/server/dist/cli.js

   # Or load individual standalone plugin modules
   PLUGIN_MODULES=/path/to/core-plugin,/path/to/my-plugin PORT=3000 bun run ../innovation/packages/server/dist/cli.js
   ```

---

## 2. How to Fix a Bug in the Engine

The core engine lives in [**`innovation`**](https://github.com/innovation-gift/innovation) as a Bun workspace with three packages:

| Package | Path | Responsibility |
| :--- | :--- | :--- |
| `@innovation/engine` | `packages/engine/src/` | Pure deterministic kernel: `run.ts` (atomic action/choice transactions), `ruleset.ts` (validation & hashing), `match.ts`, `view.ts` (per-seat secrecy/redaction), `conflicts.ts`, `config.ts`, `rng.ts` (ChaCha20 CSPRNG). |
| `@innovation/card-sdk` | `packages/card-sdk/src/` | Sandbox-pure authoring helpers (`cardctx.ts`, `helpers.ts`, `tooling.ts`, `code-hash.json`). |
| `@innovation/server` | `packages/server/src/` | Authoritative Hono HTTP + SSE + SQLite server (`app.ts`, `service.ts`, `store.ts`, `loader.ts`, `openapi.ts`). |

### Step-by-Step Bug-Fix Workflow

1. **Reproduce with a failing test first.** Add a minimal regression test in `packages/engine/test/`, `packages/card-sdk/test/`, or `packages/server/test/` using synthetic/structural fixtures (remember: `innovation` must contain **zero game-specific card names or rule packs**).
2. **Preserve kernel invariants:**
   - Keep `@innovation/engine` and `@innovation/card-sdk` free of I/O, `node:*` runtime imports, wall-clock calls, and nondeterminism.
   - Maintain atomic rollback on mid-chain exceptions/budget exhaustion and strict per-seat redaction in `project()` / `redactEvent()`.
   - If fixing an action validation bug, keep `validateAction()` and `resolve()` symmetric.
3. **Sync the SDK hash if you edited `packages/card-sdk/src/`:**
   ```sh
   bun run hash:card-sdk
   ```
   *(If `CARD_SDK_CODE_HASH` changed, rebuild `innovation` and run `bun run hash:all` in `../innovation-plugins` to confirm downstream compatibility.)*
4. **Run the full engine verification suite:**
   ```sh
   bun install
   bun run build
   bun run hash:card-sdk --check
   bun run typecheck
   bun test
   ```

---

## 3. How to Add a New Client

Any frontend, mobile app, terminal UI, or chat bridge can connect directly to `@innovation/server` over standard **HTTP + Server-Sent Events (SSE)** — no TypeScript or Bun dependency is required on the client side.

### Authoritative Server API (`GET /openapi.json`)

Start `@innovation/server` with a plugin pack (`PLUGIN_PACK=... bun run packages/server/dist/cli.js`) and fetch `GET /openapi.json` for exact request/response schemas.

| Endpoint | Auth | Purpose |
| :--- | :--- | :--- |
| `GET /health` | None | Liveness probe (`{ "status": "ok" }`). |
| `GET /openapi.json` | None | Full OpenAPI 3.1 schema for all endpoints and payloads. |
| `POST /matches` | None | Create a match (ruleset/plugins, seats, config overrides); returns `matchId` and join codes/tokens. |
| `POST /matches/:id/join` | Join code | Redeem a single-use join code to obtain a seat bearer token. |
| `GET /matches/:id` | `Bearer <token>` | Fetch current redacted per-seat `view`, `legalActions`, and `streamSeq`. |
| `GET /matches/:id/public` | `Bearer <token>` | Fetch public spectator projection (zero private hands/secrets). |
| `POST /matches/:id/validate` | `Bearer <token>` | Read-only pre-flight validation for an action before submitting. |
| `POST /matches/:id/commands` | `Bearer <token>` | Submit an idempotent action or `ctx.choose()` answer (`commandId`, `expectedVersion`). |
| `GET /matches/:id/stream` | `Bearer <token>` | Live SSE stream (`id: <streamSeq>`, `event: <type>`, `data: <json>`). Pass `Last-Event-ID` on reconnect and handle `resync` frames cleanly. |
| `GET /matches/:id/replay` | `Bearer <token>` | Deterministic replay bundle once a match finishes. |
| `GET /matches/:id/replay/frames` | `Bearer <token>` | Step-by-step replay positions for post-game playback. |

### Client Architecture Tips

- **Client-side catalog separation:** The server only sends structural `cardId` values and prompt keys. Resolve human-readable card names, rules text, localization, and card art in your client (or an optional local catalog).
- **Idempotency & optimistic retries:** Generate a unique `commandId` per user click and include `expectedVersion`; on `409 STALE_VERSION`, refresh from `GET /matches/:id` or the SSE stream.
- **Reference clients to learn from:**
  - [**`innovation-client`**](https://github.com/innovation-gift/innovation-client) — Full-featured React + TypeScript + Bun browser client with SSE sync, invite links, layered themes, and Web Audio.
  - [**`innovation-player`**](https://github.com/innovation-gift/innovation-player) — Minimal Python (`uv`) CLI client and replay stepper consuming the HTTP API directly.

---

## 4. How to Add a Bot or Train a Bot

There are two ways to contribute AI opponents: writing a **custom policy/heuristic bot**, or training and evaluating a **neural reinforcement-learning (PPO/ONNX) bot** in [`innobot`](https://github.com/innovation-gift/innobot).

### Option A — Add a Rule-Based or Custom Bot

1. **Inside [`innobot`](https://github.com/innovation-gift/innobot) (for fast headless benchmarking across all 6 sets):**
   - Implement the `Policy` (or `AsyncPolicy`) interface from `innobot/src/runner.ts`:
     ```ts
     export interface Policy {
       readonly name: string;
       select(ctx: PolicyContext): PolicyChoice; // returns { choiceIndex }
     }
     ```
   - See `innobot/src/bots.ts` (`HeuristicWeights`, `ARCHETYPE_WEIGHTS`) for reference heuristic bots (`heuristic`, `rusher`, `splay_engine`, `disruptor`).
   - Respect secrecy: make decisions solely from `ctx.view` (redacted for `ctx.seat`), `ctx.decision`, `ctx.cards`, and `ctx.memory`.
2. **Inside [`innovation-client`](https://github.com/innovation-gift/innovation-client) (for live browser matches):**
   - Implement `BotChooser` in `server/bot.ts`:
     ```ts
     export type BotChooser = (
       snapshot: Snapshot,
       catalog: Catalog,
       context?: BotChooseContext,
     ) => Promise<BotChoiceResult> | BotChoiceResult;
     ```
   - Or supply an ONNX adapter conforming to `InnobotAdapterLike` (`createServerBotAdapter()` in `innobot/src/adapter.ts`).
3. **Inside [`innovation-player`](https://github.com/innovation-gift/innovation-player) (Python HTTP bots):**
   - Add a bot strategy alongside `random`, `heuristic`, and `aggressive`, and test it with `uv run innovation simulate`.

### Option B — Train & Evaluate a Neural RL Bot (`innobot`)

**Prerequisites:** [Bun](https://bun.sh/) `1.3.14`, [`uv`](https://docs.astral.sh/uv/) (Python `>= 3.12`), and built sibling checkouts `../innovation` and `../innovation-plugins`.

1. **Export the structural 705-card feature table** (from your local catalog):
   ```sh
   bun scripts/export-cards.ts
   ```
2. **Install Python training dependencies and run PPO league training:**
   ```sh
   cd ml
   uv sync --extra train
   uv run python -m innobot.rl \
     --init ../models/v1-base --out ../runs/my-experiment \
     --iterations 4 --games 1200 --workers 8 --players 2,3,4 \
     --plugins ultimate_balanced --anchor ../models/v1-base \
     --league --device mps
   ```
   *(Switch `--device` to `cuda` or `cpu` as needed. See [`innobot/docs/TRAINING_PLAN.md`](https://github.com/innovation-gift/innobot/blob/main/docs/TRAINING_PLAN.md) and [`innobot/docs/TRAINING_REPORT.md`](https://github.com/innovation-gift/innobot/blob/main/docs/TRAINING_REPORT.md) for architecture details and evaluation methodology.)*
3. **Validate on untouched seed banks and check ONNX latency:**
   ```sh
   bun scripts/confirm-v1-base.ts models/<candidate> docs/confirm_base.json
   bun scripts/confirm-v2-ultimate.ts models/<candidate> models/v1-base docs/confirm_ultimate.json 18000000
   bun scripts/benchmark-onnx.ts models/<candidate>
   ```
4. **Verify all `innobot` checks before opening a PR** (and keep `models/`, `runs/`, and exported JSONL data untracked):
   ```sh
   bun run format:check
   bun run lint
   bun run typecheck
   bun run test

   cd ml
   uv run ruff format --check .
   uv run ruff check .
   uv run pytest
   ```

---

## Questions or Ideas?

Open an issue in the relevant repository under [**`innovation-gift`**](https://github.com/innovation-gift) with a minimal reproduction or short design proposal before starting large changes.

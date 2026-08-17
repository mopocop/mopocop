## Moacir Coppini

Product engineer — design-led, full-stack. I take a problem from the user
conversation through to the shipped code, on both sides of the API.

Nine years across US, UK and Nordic product teams. These days most of my work is
building the AI tooling the teams around me run on: Cursor toolkits, MCP servers,
agent skills and the guardrails that let designers ship production code safely.

Most of what I build lives in private company repos, so this account is
deliberately small — it holds what's mine to publish.

---

### [Tarkov MoA](https://github.com/mopocop/Tarkov-moa)

A live quest map for a game that offers no API, no plugin surface, and no way to
ask it anything.

**Tauri 2** desktop app — React + TypeScript front end, a **Rust** core for the
filesystem work, and a **Node WebSocket relay** for real-time squad sync,
self-hosted behind Tailscale Funnel. Live state comes from passively reading
files the game already writes: tailing its logs for quest events, parsing
screenshot filenames for player position. Six languages, signed auto-updates,
MIT.

The [architecture notes](https://github.com/mopocop/Tarkov-moa/blob/main/ARCHITECTURE.md)
cover the design decisions — and the investigation into what turned out to be
impossible, which is the more interesting half.

---

`TypeScript` · `React` · `Rust` · `Node` · `PostgreSQL` · `Tauri` · `Cursor` · `Claude Code`

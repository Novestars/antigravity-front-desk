# Antigravity Front Desk (`front-desk`)

> **Fast Front-Desk (`Gemini 4 Neon Low`) + Deep Background Workers (`Gemini 4 Neon High`)** for Google Antigravity.

## Why This Plugin Exists

When using a high-reasoning model (like `Gemini 4 Neon (High)`) in your main Antigravity chat, even quick Q&A, code reading, and simple reviews feel sluggish because every turn goes through deep reasoning. On the other hand, switching your main thread to a fast, low-effort model (`Gemini 4 Neon (Low)`) makes chat snappy, but standard subagents (`agents/*.md`) only support abstract tier aliases (`inherit`, `pro`, `flash`, `flash_lite`)—where `inherit` downgrades your background worker too, `pro` currently maps to Hydrogen XHigh, and explicit model IDs like `gemini-4-neon-high` are silently ignored.

This plugin solves that by repurposing Antigravity's native `/swarm` mode as a **decoupled front-desk / background architecture**:

| Layer | Model | Role |
| :--- | :--- | :--- |
| **Main Chat (Coordinator)** | Whatever you pick (recommended: `Gemini 4 Neon (Low)`) | Instant chat, Q&A, code reading, routine reviews, web search, summaries, small edits, and fast delegation |
| **Background Workers (`/swarm`)** | Pinned to **`Gemini 4 Neon (High)`** | Heavy multi-file edits, deep codebase audits, long builds/tests, iterative debugging |

Finished workers stay asleep (`waiting`) at zero token cost and can be woken up with full context for follow-up tasks.

## Installation

1. Copy this folder into your global Antigravity plugins directory:
   ```bash
   mkdir -p ~/.gemini/config/plugins
   cp -r antigravity-front-desk ~/.gemini/config/plugins/front-desk
   ```
2. Verify it appears as **Front Desk** in Antigravity's **Customizations / Plugins** panel and is enabled.

## Usage

1. Set your main conversation model to **`Gemini 4 Neon (Low)`** (you can freely switch between `Low`, `Medium`, and `High` at any time).
2. Start a working session with `/swarm` (for example: `/swarm Let's work on refactoring the auth module`).
3. Chat normally:
   - Light tasks (reading code, reviewing a PR, searching docs, summarizing) are answered immediately by the front desk.
   - Heavy tasks are automatically dispatched to a `/swarm` worker pinned to **`Gemini 4 Neon (High)`**, while your main chat stays completely free.

## Customization

Edit `rules/AGENTS.md` to change the pinned background model name (e.g., if you prefer another model from `agy models`) or adjust what you consider front-desk vs. background work.

## Feature Requests for the Antigravity Team

This plugin works around two current platform limitations that would be awesome to have natively:
1. **Explicit model IDs in `agents/*.md` & `invoke_subagent`** (or user-configurable tier mappings for `pro` / `flash`), so non-swarm subagents can pin `gemini-4-neon-high` without falling back to `inherit` or mapping `pro` to Hydrogen.
2. **Optional default `/swarm` mode** (global or per-workspace setting) so power users don't have to type `/swarm` at the start of every new conversation.

## License

MIT

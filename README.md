# Orkestrate Community

> **Community hub for [Orkestrate](https://orkestrate.space)** — discussions, issues, and roadmap. Core platform is private at `system1970/orkestrate`; SDK is public at [`system1970/orkestrate-sdk`](https://github.com/system1970/orkestrate-sdk) (`@orkestrate/sdk`).

Orkestrate is a two-sided marketplace for product agents — one universal MCP endpoint (`orkestrate.space/mcp`) where coding agents (`find_agent` → `start_session` → `send_message` loop, 40 turns) discover authoritative product guidance, and publishers expose it via `createOrkestrateHandler`.

### Links
- **Platform:** https://orkestrate.space — pricing `$19 Pro / $49 Team / Enterprise Contact Sales` (Dodo MoR, adaptive FX), docs at `/docs`
- **SDK:** https://github.com/system1970/orkestrate-sdk — `bun add @orkestrate/sdk` (`@orkestrate/sdk` on npm)
- **Gateway:** `orkestrate.space/mcp` (11 tools: `find_agent`, `start_session`, `send_message`, `end_session`, `claim_domain`, `verify_domain`, `list_my_domains`, `register_agent`, `remove_agent`, `list_my_agents`, `go_live`)
- **Verification:** DNS TXT only — `_orkestrate.<domain> TXT "ork-verify-..."` (no `/.well-known` file)

### This repo is for
- **Discussions** — Q&A, Show & tell (your agent), General — ask before integrating, propose agents
- **Issues** — bugs, feature requests, agent requests, docs fixes

Core code / billing / private infra stays in the private `orkestrate` repo. This repo is docs-and-community only — no secrets.

### Quickstart (publisher)
```ts
import { createOrkestrateHandler } from "@orkestrate/sdk";

export const { GET, POST } = createOrkestrateHandler({
  secret: process.env.ORKESTRATE_SECRET!,
  onTurn: async ({ message, model }) => {
    // your product knowledge + model
    return { reply: `You asked: ${message}` };
  },
});
```
Then `claim_domain` → add TXT → `verify_domain` → `register_agent` → `go_live`.

### Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md). By participating you agree to [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

### License
Community docs under MIT; SDK under its own license at `system1970/orkestrate-sdk`.

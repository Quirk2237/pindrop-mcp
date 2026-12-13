# PinDrop MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-quirk2237-pindrop-mcp-27d766b7/badge.svg)](https://www.tensorblock.co/mcp/servers/github-quirk2237-pindrop-mcp-27d766b7)

Visual website feedback that closes the loop inside **Claude Code**, **Cursor**, **OpenAI Codex**, **Gemini CLI**, and any MCP client.

Clients and teammates click anywhere on a live web page or staging preview to drop numbered feedback pins — with zero signup and zero browser extensions. Your coding agent connects to PinDrop's hosted Streamable HTTP MCP server (`https://mcp.pindrop.page`), reads the pin's route, DOM selector, viewport, screenshot, and comment thread, fixes the code, and resolves the pin once production is live.

- **Hosted MCP Endpoint:** `https://mcp.pindrop.page` (`streamable-http`, OAuth PKCE + Bearer API keys)
- **Website:** [pindrop.page](https://www.pindrop.page) *(PinDrop visual website feedback — unrelated to Pindrop Security)*
- **Docs & REST API:** [pindrop.page/guide](https://www.pindrop.page/guide) · [pindrop.page/mcp](https://www.pindrop.page/mcp) · [pindrop.page/llms.txt](https://www.pindrop.page/llms.txt)
- **MCP Comparison Hub:** [pindrop.page/alternatives/mcp-visual-feedback](https://www.pindrop.page/alternatives/mcp-visual-feedback)

---

## Install (1 Command)

PinDrop's MCP server is hosted — no local server, Docker container, or build step required. Auth uses browser OAuth (S256 PKCE) by default, with `Authorization: Bearer pdp_...` API keys also supported at [pindrop.page/mcp](https://www.pindrop.page/mcp).

### Universal (any supported client)
```bash
npx -y add-mcp https://mcp.pindrop.page -n pindrop -g
```

### Claude Code
```bash
claude mcp add -t http -s user pindrop https://mcp.pindrop.page
```

### OpenAI Codex CLI
```bash
codex mcp add pindrop --url https://mcp.pindrop.page && codex mcp login pindrop
```

### Gemini CLI
```bash
gemini mcp add --transport http pindrop https://mcp.pindrop.page
```

### Cursor / VS Code / Generic MCP JSON
Add to `~/.cursor/mcp.json` or `.vscode/mcp.json`:
```json
{
  "mcpServers": {
    "pindrop": {
      "type": "http",
      "url": "https://mcp.pindrop.page"
    }
  }
}
```

### CLI Quickstart (No Restart Needed)
```bash
npx -y pindrop@latest init
```

---

## How the `"fix pin 4"` Loop Works

1. **Share a review link** — Reviewers open your live URL, Vercel preview, or authenticated app via a share link or lightweight `<script>` tag. No account or extension needed.
2. **Pull open pins in your editor** — Ask your agent *"what feedback is open?"* or *"fix pin 4"*. It calls `pindrop_list_open_pins` and `pindrop_get_pin_context` to inspect the comment, route, CSS selector, viewport dimensions, and screenshot.
3. **Fix, deploy, and resolve** — The agent edits your codebase, marks the pin `in_progress`, verifies the production deploy, and calls `pindrop_resolve_pin` with a plain-English summary so your reviewer sees it turn green on the live page.

See [`SKILL.md`](./SKILL.md) (also published at [pindrop.page/skills/pindrop/SKILL.md](https://www.pindrop.page/skills/pindrop/SKILL.md)) for the full agent operating protocol.

---

## Available MCP Tools (18)

| Tool | Purpose |
|---|---|
| `pindrop_list_projects` | List owned PinDrop projects with review URLs and open/total pin counts |
| `pindrop_create_project` | Create a PinDrop project from any live or staging URL and return its `shareUrl` |
| `pindrop_update_project` | Update a project's target URL or title |
| `pindrop_archive_project` | Archive a finished project |
| `pindrop_list_open_pins` | List open feedback pins (supports `projectHint` to auto-match the current repo) |
| `pindrop_list_resolved_pins` | List resolved pins for a project |
| `pindrop_get_pin_context` | Fetch full pin detail: comment thread, route, DOM anchor, viewport, and screenshot |
| `pindrop_create_pin` | Programmatically drop a pin with coordinates, viewport, and DOM anchor |
| `pindrop_edit_pin` | Edit the original pin text |
| `pindrop_delete_pin` | Delete a duplicate or invalid pin |
| `pindrop_add_pin_comment` | Reply on a pin thread |
| `pindrop_edit_pin_comment` | Edit an authored thread reply |
| `pindrop_delete_pin_comment` | Delete an authored thread reply |
| `pindrop_set_pin_status` | Mark a pin `open` or `in_progress` |
| `pindrop_resolve_pin` | Mark a pin resolved with a plain-English completion note |
| `pindrop_claim_sandbox` | Claim a sandbox review session into your account |
| `pindrop_account_status` | Check current plan tier and usage limits |
| `pindrop_get_billing_link` | Generate a billing/upgrade link for the connected account |

---

## Pricing (Hosted MCP Included on Every Tier)

| Plan | Price | Limits |
|---|---|---|
| **Free** | **$0** | 5 projects, 10 pins/project, unlimited link reviewers, hosted MCP + REST API included, sessions never expire |
| **Solo** | **$15/mo** ($144/yr) | Unlimited projects and pins |
| **Studio** | **$39/mo** ($384/yr) | Flat workspace pricing, unlimited team members and projects, team MCP, pin translation, priority support |

Full breakdown: [pindrop.page/pricing](https://www.pindrop.page/pricing) · Machine-readable: [pindrop.page/pricing.md](https://www.pindrop.page/pricing.md)

---

## Registry & Discovery Metadata

- **MCP Registry Manifest:** [`server.json`](./server.json) (`page.pindrop/pindrop`)
- **Plugin Manifest:** [`mcp.json`](./mcp.json)
- **OAuth Protected Resource Metadata:** `https://mcp.pindrop.page/.well-known/oauth-protected-resource`
- **Agent Skill:** [`SKILL.md`](./SKILL.md)

## License

MIT — see [`LICENSE`](./LICENSE).

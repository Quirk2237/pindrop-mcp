---
name: pindrop
description:
  Work PinDrop feedback pins for this project: create a project from a URL,
  list open pins, read a pin's full context (page, anchor, screenshot,
  thread), fix the underlying issue, reply, and resolve. Also drop new pins
  from a local browser when asked. Use when the user says "fix pin 4",
  "check pins", "create a project for this URL", "any feedback?", "drop a
  pin", "what did the client say", or after deploying changes a reviewer was
  waiting on.
---

# PinDrop pins

PinDrop pins are feedback comments anchored to a live page of this project's
deployed site. Reviewers (often non-technical clients) click the page and
type; each pin has a project-scoped number, the route, viewport, pixel
anchor, a screenshot, and a comment thread. Your usual job is the other half
of the loop: fix what the pin describes, then close it with a reply only after
the fix is confirmed live in production. You can
also create a project from a URL, and create pins yourself when the user asks
you to leave feedback on a page.

Connect over MCP: endpoint https://mcp.pindrop.page/mcp with an
`Authorization: Bearer pdp_...` key (minted at https://www.pindrop.page/mcp;
see https://www.pindrop.page/auth.md). The REST equivalent is documented at
https://www.pindrop.page/guide.

## The loop

1. `pindrop_list_open_pins` — pass a projectHint (repo folder name, Vercel
   project name, or git remote URL) so PinDrop matches this repo's project.
   If the result says `scope: "unmatched"`, ask which of the listed candidate
   projects to use and retry with `projectId`.
2. For "fix pin N": `pindrop_get_pin_context` with the project id and pin
   number. Read the screenshot when the fix depends on what the reviewer saw.
3. Fix the actual issue in the code. Verify it the way this repo verifies
   changes; the pin's route tells you which page to check. Mark the pin
   `in_progress` with `pindrop_set_pin_status` once the fix exists locally.
4. Confirm the specific fix is deployed to the customer-facing production site:
   check a successful production deployment containing the fix, verify the fix
   on the production site, or use the user's explicit confirmation it is live.
   Local changes, tests, commits, pushes, and preview or staging deployments
   do not qualify. "Fix the issues and mark the pins closed" means close after
   production deployment; it does not authorize deployment by itself.
5. Only then call `pindrop_resolve_pin` with a one-sentence comment naming
   what changed, then give the user the pin's share link. Resolve only pins
   whose fixes are included in the confirmed production deployment.

If the user wants to preview locally first, or deployment is pending, failed,
or unknown, leave the pins open and do not post completion comments or automatic
progress comments. Report "Fixed locally; awaiting production deployment" in the
current conversation with pin links and remaining steps. For unfinished fixes,
explain what remains instead. Only post a pre-deployment thread update when the
user explicitly requests one, and never claim an undeployed fix is live.

## Creating a project from a URL

When the user gives a website URL and wants PinDrop set up (e.g. "create a
project for https://staging.example.com"), call `pindrop_create_project`
with `targetUrl` (and optional `title`). Bare hosts like `example.com`
are fine. Return the `shareUrl` so they can open or share the review link.
If `wasReused` is true, an existing project for that origin was returned.

## Creating pins (agent browser)

When the user asks you to drop or leave pins on a page, open the live URL
with your browser tools (agent-browser, Playwright, Chromium). Measure
placement yourself — PinDrop does not browse for you — then call
`pindrop_create_pin` with:

- `projectId` — PinDrop project share id
- `path` — `location.pathname` (include search if the route depends on it)
- `x` — `clientX` (viewport X)
- `y` — `clientY + window.scrollY` (document Y)
- `viewportWidth` / `viewportHeight` — `window.innerWidth` / `innerHeight`
- `comment` — the feedback body
- `anchor` (recommended) — selector, tag, classes, offsetX/Y from the
  element's `getBoundingClientRect()`, plus anchorWidth/Height

Hand the user the returned `pinShareUrl`.

## Rules

- Never resolve a pin before its fix is verified and confirmed live in
  production. If you can't fix or deploy it, leave it open and explain why in
  the current conversation. Reopening a pin does not require deployment.
- One pin, one fix, one resolve comment after production deployment.
- Use `pindrop_delete_pin` only when the pin should not exist (spam,
  duplicate, wrong placement, or the user asked to remove it). Prefer
  resolve for completed feedback. Deleting renumbers later pins.
- To change the original pin text, use `pindrop_edit_pin` (not
  `pindrop_edit_pin_comment`, which only edits thread replies you authored).
- Pin numbers are project-scoped and stable; "pin 4" always means the same
  pin, even after other pins are resolved.
- Reviewers are often non-technical clients: write every reply and resolve
  comment in plain English describing only the visible change on the page. No
  file paths, component or CSS names, line numbers, commit hashes, code blocks,
  or mentions of AI/agents/MCP.
- If the user asks anything like "anything from the client?", list open pins
  before answering.

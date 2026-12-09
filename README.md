# Angel Mail plugins

The Angel Mail plugin for Claude, ChatGPT, Cursor and Grok Bot. It connects your assistant to your Angel Mail inbox through Angel Mail's MCP server (`https://app.angelmail.io/mcp`), with a skill that explains how to use it. Drafts and send requests wait in Angel Mail → Agent drafts for your review, and by default you send them yourself. If you allow a connection to send, the assistant can send only after showing you the full email and getting your explicit yes for that exact email.

The plugin is in [`plugins/angel-mail/`](plugins/angel-mail/README.md). One folder serves every app:

| App | Reads |
|---|---|
| Claude (Claude Code, claude.ai, the desktop app) | `.claude-plugin/plugin.json`, `.mcp.json`, `skills/` |
| ChatGPT and Codex | `plugin.json` (Agent Plugins, `extensions.com.openai`), `mcp.json`, `skills/` |
| Cursor and Grok Bot | `.cursor-plugin/plugin.json`, `cursor-mcp.json`, `skills/` |

## Install

Once each directory lists it, search for **Angel Mail** in Claude's directory, ChatGPT's Plugins, or the Plugins page in Cursor and Grok Bot. Before that:

Claude Code:

```
/plugin marketplace add PirateKing44/angel-mail-plugins
/plugin install angel-mail@angel-mail
```

Then type `/mcp`, pick angel-mail and choose Authenticate.

Codex:

```
codex plugin marketplace add PirateKing44/angel-mail-plugins
codex plugin add angel-mail@angel-mail
```

Any app that takes a custom MCP connector (claude.ai, ChatGPT, Grok Bot, grok.com, Cursor) can also add `https://app.angelmail.io/mcp` directly and sign in.

## Recipient privacy

Angel Mail's Read Status feature uses an image and redirected links to record opens and link clicks in tracked emails. The plugin's skill instructs Claude to turn tracking off when it requests a send and to remind users to turn off Read Status before manually sending a draft. For previously tracked emails, the skill requires users to confirm that recipients were informed and agreed before Claude looks up read status. See the [Angel Mail privacy policy](https://angelmail.io/privacy).

## Try it in Claude

- Which unread emails from today need a reply? Summarize each one.
- Find my latest conversation with Jordan about the proposal and summarize the open questions.
- Draft a reply to Jordan asking for a revised delivery date. Save it in Angel Mail for review.

For setup help, see the [Angel Mail docs](https://angelmail.io/docs) or email [Angel Mail support](mailto:angel@angelmail.io).

## Releasing

Raise `version` in `plugins/angel-mail/.claude-plugin/plugin.json`, `plugin.json` and `.cursor-plugin/plugin.json` together, then check with `claude plugin validate plugins/angel-mail`.

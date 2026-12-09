# Angel Mail for Claude

Angel Mail connects Claude to your Gmail inboxes through the Angel Mail MCP server. Search and triage messages, summarize threads, and draft replies. Drafts and send requests wait in Angel Mail → Agent drafts for you to review. Sending from Claude requires that you enable it on the connection and explicitly approve the full email preview.

The Claude Marketplace submission lives in [plugins/angel-mail](plugins/angel-mail/README.md). See the [default branch](https://github.com/PirateKing44/angel-mail-plugins/tree/main) for the multi-platform package and manual installation instructions.

## Recipient privacy

Angel Mail's Read Status feature uses an image and redirected links to record opens and link clicks in tracked emails. The plugin's skill instructs Claude to turn tracking off when it requests a send and to remind users to turn off Read Status before manually sending a draft. For previously tracked emails, the skill requires users to confirm that recipients were informed and agreed before Claude looks up read status. See the [Angel Mail privacy policy](https://angelmail.io/privacy).

## Try it in Claude

- Which unread emails from today need a reply? Summarize each one.
- Find my latest conversation with Jordan about the proposal and summarize the open questions.
- Draft a reply to Jordan asking for a revised delivery date. Save it in Angel Mail for review.

For setup help, see the [Angel Mail docs](https://angelmail.io/docs) or email [Angel Mail support](mailto:angel@angelmail.io).

## Releasing

Raise `version` in `plugins/angel-mail/.claude-plugin/plugin.json`, then run `claude plugin validate plugins/angel-mail`.

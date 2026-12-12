# What is this?

We had an old slackbot implementation, which synced discord messages to slack and vice versa.
See https://github.com/cakephp/discord-slack-bridge

But this broke when Slack [changed their API](https://api.slack.com/changelog/2024-09-legacy-custom-bots-classic-apps-deprecation#legacy-custom-bots)
and discontinued the RTM API. Therefore, it was time to replace it.

The current solution is to use [n8n](https://n8n.io/), a powerful workflow automation tool which can do so much more than just bridging Discord and Slack.


## Where is it set up?

It runs inside our [apps.cakephp.org](https://apps.cakephp.org) Server which hosts a bunch of dokku based apps.

The URL is https://automation.cakephp.org - for Backend access please ask a core member or [@lordsimal](https://github.com/LordSimal)


## How does it work?

The bridge is made of four n8n workflows and one n8n Data Table.
Four channels are bridged: `#support`, `#dev`, `#random` and `#slackbot-test`.

| Workflow | Trigger | What it does |
|---|---|---|
| Slack => Discord Chat Sync | Slack app events | Posts new Slack messages, files, images and GIFs to Discord. Forwards reactions, edits and deletions to the two workflows below. |
| Discord => Slack Chat Sync | Discord community trigger | Posts new Discord messages, attachments and GIFs to Slack. |
| Slack <=> Discord Reaction Sync | Called by Slack => Discord + Discord reaction triggers | Mirrors emoji reactions in both directions. |
| Slack <=> Discord Edit & Delete Sync | Called by Slack => Discord + a schedule (every minute) | Mirrors edits and deletions in both directions. |

### Chat Sync Message Links (Data Table)

Reactions, edits and deletions need to know which Slack message belongs to which Discord message.
Every time a message is bridged, both chat sync workflows store a row in the `Chat Sync Message Links` Data Table:

| Column | Content |
|---|---|
| `slack_channel` | Slack channel ID |
| `slack_ts` | Slack message timestamp (Slack's message ID) |
| `discord_channel` | Discord channel ID |
| `discord_message_id` | Discord message ID |
| `discord_edited` | Last Discord edit that was already synced to Slack |

A Slack message with several files becomes several Discord messages, so it can have several rows.
Rows are removed again when the message is deleted.


## Slack => Discord Chat Sync

This uses the n8n built-in Slack trigger, which receives **all** events of the Slack app (`any_event`).
A Slack app can only send its events to one URL, so this workflow is the single entry point for everything that happens in Slack:

- **New messages** (`message` events, bot messages filtered out) are posted to the mapped Discord channel as `<user> said:` followed by the text.
- **Reactions** (`reaction_added` / `reaction_removed`) are forwarded to *Slack <=> Discord Reaction Sync*.
- **Edits and deletions** (`message_changed` / `message_deleted`) are forwarded to *Slack <=> Discord Edit & Delete Sync*.

Each channel needs to be mapped individually to a Discord channel, since we
- don't want to sync every channel and
- some channels may have different names in Slack and Discord

### Message formatting

Slack sends text in its own "mrkdwn" format, which the `Convert Slack Formatting` node translates for Discord:

- Links: `<https://cakephp.org/|cakephp.org>` becomes `https://cakephp.org/`, links with a different label become Discord masked links `[label](url)`.
- `&amp;`, `&lt;` and `&gt;` are decoded (only those three, Slack escapes nothing else).
- Channel mentions `<#C123|dev>` become `#dev`, user mentions `<@U123>` become `@U123` (user IDs are not resolved to names yet).
- `@here`, `@channel` and `@everyone` get a zero-width space after the `@`, so they never ping the whole Discord server.
- Images posted as Slack image blocks (e.g. `/giphy`) are appended as URLs, so Discord embeds them.

### Files

Messages with files (`file_share`) are split into one item per file, the file is downloaded with the Slack credential and uploaded to Discord together with the message text.

### Slack app requirements

The workflows rely on at least these settings of the Slack app (check them first if something stops working):

- Bot scopes: `reactions:read` and `reactions:write` for reaction sync, `chat:write` and `chat:write.customize` for posting with the Discord user name, `files:read` for downloading files, plus the history/read scopes the trigger needs
- Bot events: the `message.*` events of the bridged channels (`#dev` is a private channel), `reaction_added`, `reaction_removed`
- The app has to be a member of every bridged channel.

After adding scopes or events, the app has to be reinstalled in the workspace.

### Debugging Slack Messages with manual triggers in n8n

N8N 2.0 now has a better way to debug workflow runs via looking at the "Executions" tab in the n8n UI.

This shows you directly which data gets sent for which trigger so you have a better overview of the data and can easily debug it.


## Discord => Slack Chat Sync

This one was a bit more tricky, since Discord doesn't have a built-in trigger for new messages.

We needed to add a [community node](https://www.npmjs.com/package/n8n-nodes-discord-trigger) which adds a trigger for new messages in Discord channels.

This new bot also needed access to the [Gateway Intents](https://discord.com/developers/docs/events/gateway#gateway-intents) API, which was not present in the old bot we had till now.

Therefore, a new bot was created and was added to the CakePHP Discord server - very creatively named "CakePHP-Slack-Bot"

With that community node installed and the new bot added to the Discord server, we were now able to add a trigger for new messages in Discord channels.

Messages are posted to Slack with the Discord user name as the sender name (`chat:write.customize`), attachments are added as URLs.

### GIFs from the Discord GIF picker

The Discord GIF picker posts links to GIF pages (currently `klipy.com`, also Tenor or Giphy).
KLIPY pages are behind a Cloudflare challenge, so Slack can't unfurl them and only shows the link.

For messages containing such a link the workflow:

1. waits 2 seconds (Discord adds the embed to the message asynchronously),
2. fetches the message from the Discord API,
3. takes the animated preview of the embed and requests it from Discord's media proxy as a real GIF (`<proxy_url>?format=gif`),
4. posts it to Slack as an image block via `chat.postMessage`.

If Slack rejects the image block, the original message with the link is posted instead.


## Slack <=> Discord Reaction Sync

- **Slack → Discord**: called by *Slack => Discord Chat Sync*. Looks up the Discord message, then the Discord bot adds or removes the same emoji.
- **Discord → Slack**: two Discord triggers (`message-reaction-add` / `message-reaction-remove`). Looks up the Slack message, then the Slack app adds or removes the same emoji.

Details:

- Reactions always come from the bots, so three 👍 in Slack show up as a single 👍 by the bot in Discord.
  A mirrored reaction is only removed once **no** user on the original side has that reaction anymore.
- The bots' own reactions are ignored on both sides, so reactions don't loop back and forth.
- Slack uses short names (`:+1:`, `:+1::skin-tone-3:`), Discord uses Unicode emoji.
  The `Translate Emoji` node maps between them using [iamcal/emoji-data](https://github.com/iamcal/emoji-data), the data set Slack itself uses.
  The list is downloaded once and cached in the workflow's static data; if the download fails, a small built-in list of common emoji is used.
  To update it, change `EMOJI_DATA_URL` in that node to a newer release, the cache is refreshed on the next reaction.


## Slack <=> Discord Edit & Delete Sync

### Slack → Discord (instant)

Called by *Slack => Discord Chat Sync* with `message_changed` and `message_deleted` events.

- **Edit**: the text gets the same formatting conversion as new messages and replaces the text of every linked Discord message.
  The `<user> said:` first line is kept. Edits by bots, link preview updates (text unchanged) and thread tombstones are ignored.
- **Delete**: every linked Discord message is deleted and the links are removed from the Data Table.

### Discord → Slack (every minute)

The installed Discord trigger has no events for edited or deleted messages, so a schedule polls Discord every minute:

1. Load all links created in the last 7 days.
2. Fetch the newest 100 messages of each of the 4 bridged Discord channels.
3. **Deleted**: a linked message that is not returned anymore (and is newer than the oldest message returned) was deleted.
   The linked Slack message is deleted with `chat.delete` and the link is removed.
4. **Edited**: a message written by a human whose `edited_timestamp` differs from `discord_edited` was edited.
   The linked Slack message is updated with `chat.update` (URLs are marked up as Slack links, because `chat.update` doesn't auto-link them) and `discord_edited` is stored.

To keep the execution list clean, this workflow only saves **failed** executions.
When debugging, temporarily enable saving successful executions in the workflow settings.


## Limitations

- Reactions, edits and deletions only work for messages that were bridged after the Data Table was introduced (December 2026). Older messages have no link.
- Discord edits and deletions are detected by polling: they show up in Slack after up to ~1 minute, and only for the newest 100 messages per channel from the last 7 days.
- Edits only go from the original to its copy. The bots can't edit messages of other users, so editing a bridged copy doesn't change the original.
- Deletions go both ways on a best-effort basis: deleting a copy also deletes the original, if the bot is allowed to.
  - Discord: the bot needs the **Manage Messages** permission to delete other users' messages.
  - Slack: a bot token can only delete its own messages, so deleting the Discord copy of a Slack user's message doesn't remove the Slack original.
- Reactions are aggregated per emoji (the bot reacts once, no matter how many users reacted).
- Custom emoji (Slack workspace emoji or Discord server emoji) can't be mirrored and are skipped.
- Slack user mentions show the user ID (`@U123`) instead of the name in Discord.
- Discord messages are posted to Slack mostly as-is; Discord markdown is not converted.
- The Discord channel IDs are hardcoded in several places (Switch nodes, the Discord triggers, `Synced Discord Channels` and the channel map in `Post GIF to Slack`). Adding a channel means updating all of them.


## Persisting community nodes in dokku

At first there was a problem with the community node not being persisted in the Dokku app.
After a rebuild, the community node was not available anymore.

Fortunately, @d1ceward - who provided the initial Dokku setup - found a solution to this problem.
https://github.com/d1ceward-on-dokku/n8n_on_dokku/issues/4

```bash
dokku storage:ensure-directory automation --chown false
chown 1000:1000 /var/lib/dokku/data/storage/automation
dokku storage:mount automation /var/lib/dokku/data/storage/automation:/home/node/.n8n
```

With that, the community node is now persisted across rebuilds and restarts.

But I am not sure how to update community nodes yet...


## Updating to newer N8N 2.0 version

There are 2 things that need to be done:

1. Update the runner on the apps.cakephp.org Server via `dokku git:from-image automation-runners n8nio/runners:2.18.0`
2. Update the Dockerfile `N8N_VERSION` Arg to use the same version and push the commit to trigger the deploy
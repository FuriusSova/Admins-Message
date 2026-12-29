# CSGORoll chat relay for Telegram

This Node.js bot watches the live chat on CSGORoll and forwards new messages to two Telegram chats. Each notification includes the sender's nickname, role tag and message.

| Role detected on the page | Destination in [options.js](options.js) |
| --- | --- |
| Moderator, Owner or Developer | `mainChatId` |
| Other captured roles | `secondaryChatId` |

## Configure and start

1. Create a Telegram bot, add it to both destination chats and allow it to send messages. Use private test chats for the first run.
2. Replace both chat IDs in `options.js`. Put `BOT_TOKEN=your_token` in a local, untracked `.env` file.
3. With Node.js, npm and a Chromium-compatible environment, run `npm ci` and then `npm start` from the repository root.
4. Send `/start` to the bot. The first request returns “- Activated -” and starts the browser. Subsequent requests share the same running observer.

[The observer](index.js) listens for new chat elements. It does not import history. If activation succeeds but messages stop arriving, check the page structure and the bot's permissions in **both** chats. Only relay messages you have permission to share.

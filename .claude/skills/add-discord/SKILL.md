---
name: add-discord
description: Add Discord support to NanoClaw. Can replace WhatsApp or run alongside it.
---

# Add Discord Support

## 1. Install Dependencies

```bash
npm install discord.js
```

## 2. Configure Credentials

Ask the user:
> Please provide your **Discord Bot Token**.
> You can get this from the Discord Developer Portal (https://discord.com/developers/applications).

Add the token to `.env` (ask user for the value):
```bash
echo "DISCORD_TOKEN=your_token_here" >> .env
```

Update `src/config.ts` to export the token:
```typescript
export const DISCORD_TOKEN = process.env.DISCORD_TOKEN;
```

## 3. Choose Integration Mode

Ask the user:
> Do you want to **replace** WhatsApp with Discord, or **add** Discord alongside WhatsApp?
>
> 1. **Replace**: Removes WhatsApp support. Cleaner if you only use Discord.
> 2. **Add**: Keeps WhatsApp support. You can use both.

### Option 1: Replace WhatsApp

1.  **Remove WhatsApp dependencies**:
    ```bash
    npm uninstall @whiskeysockets/baileys
    ```

2.  **Modify `src/index.ts`**:
    *   Remove all `baileys` imports.
    *   Import `Client`, `GatewayIntentBits`, `Partials`, `ChannelType` from `discord.js`.
    *   Replace `sock` variable with `let client: Client;`.
    *   **Implement `connectDiscord`**:
        ```typescript
        async function connectDiscord() {
          client = new Client({
            intents: [
              GatewayIntentBits.Guilds,
              GatewayIntentBits.GuildMessages,
              GatewayIntentBits.MessageContent,
              GatewayIntentBits.DirectMessages
            ],
            partials: [Partials.Channel]
          });

          client.on('ready', () => {
            logger.info(`Logged in as ${client.user?.tag}`);
            syncGroupMetadata().catch(err => logger.error({ err }, 'Initial sync failed'));
            startSchedulerLoop({ /* ... params ... */ });
            startIpcWatcher();
            // Start message loop if needed or rely on events
          });

          client.on('messageCreate', async (msg) => {
            if (msg.author.bot) return;
            const chatJid = msg.channelId;
            const timestamp = msg.createdAt.toISOString();

            storeChatMetadata(chatJid, timestamp);

            if (registeredGroups[chatJid]) {
              storeMessage({
                key: { remoteJid: chatJid, id: msg.id, fromMe: false },
                messageTimestamp: Math.floor(msg.createdTimestamp / 1000),
                pushName: msg.author.username,
                message: { conversation: msg.content }
              } as any, chatJid, false, msg.author.username);

              // Process immediately or let loop handle it
              await processMessage({
                id: msg.id,
                chat_jid: chatJid,
                sender: msg.author.id,
                sender_name: msg.author.username,
                content: msg.content,
                timestamp: timestamp
              });
            }
          });

          await client.login(DISCORD_TOKEN);
        }
        ```
    *   **Update `sendMessage`**:
        ```typescript
        async function sendMessage(jid: string, text: string): Promise<void> {
          try {
            const channel = await client.channels.fetch(jid);
            if (channel && channel.isTextBased()) {
              await channel.send(text);
              logger.info({ jid, length: text.length }, 'Message sent');
            }
          } catch (err) {
            logger.error({ jid, err }, 'Failed to send message');
          }
        }
        ```
    *   **Update `syncGroupMetadata`**:
        Fetch all text channels from `client.guilds.cache`.
    *   **Update `main`**: Call `connectDiscord()` instead of `connectWhatsApp()`.

### Option 2: Add Discord Alongside

1.  **Modify `src/index.ts`**:
    *   Import Discord types.
    *   Add `let discordClient: Client;`.
    *   Add `connectDiscord` function (similar to above, but without replacing `sock` or removing WhatsApp logic).
    *   **Update `sendMessage`**:
        ```typescript
        async function sendMessage(jid: string, text: string): Promise<void> {
          // Discord channels are usually numeric IDs
          if (/^\d+$/.test(jid)) {
            try {
              const channel = await discordClient.channels.fetch(jid);
              if (channel && channel.isTextBased()) {
                await channel.send(text);
                logger.info({ jid, length: text.length }, 'Discord message sent');
              }
            } catch (err) {
              logger.error({ jid, err }, 'Failed to send Discord message');
            }
          } else {
            // Fallback to WhatsApp
            try {
              await sock.sendMessage(jid, { text });
              logger.info({ jid, length: text.length }, 'WhatsApp message sent');
            } catch (err) {
              logger.error({ jid, err }, 'Failed to send WhatsApp message');
            }
          }
        }
        ```
    *   **Update `main`**: Call `connectDiscord()` AND `connectWhatsApp()`.
    *   **Update `syncGroupMetadata`**: Sync from both.

## 4. Rebuild and Restart

```bash
npm run build
```

Restart the service:

**macOS**:
```bash
launchctl kickstart -k gui/$(id -u)/com.nanoclaw
```

**Linux/Docker**:
Restart the container or process.

## 5. Usage

1.  **Invite the Bot**: Create an invite link for your bot with "Read Messages", "Send Messages", and "Message Content" permissions.
2.  **Register a Channel**:
    *   Send `@Andy` (or your trigger) in a Discord channel.
    *   Check logs for the Channel ID (JID).
    *   Register it normally via Claude or DB.

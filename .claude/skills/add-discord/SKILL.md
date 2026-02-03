---
name: add-discord
description: Add Discord support to NanoClaw. Can be used alongside or instead of WhatsApp.
---

# Add Discord Support

This skill adds Discord support to NanoClaw. You can use it alongside WhatsApp (multi-channel) or as a replacement.

## Prerequisites

1.  **Create a Discord Application**:
    *   Go to the [Discord Developer Portal](https://discord.com/developers/applications).
    *   Click **New Application** and give it a name (e.g., "NanoClaw").
    *   Go to the **Bot** tab and click **Add Bot**.
    *   **IMPORTANT**: Under "Privileged Gateway Intents", enable **Message Content Intent**, **Server Members Intent**, and **Presence Intent**.
    *   Copy the **Token** (click "Reset Token" if needed). You will need this shortly.

2.  **Invite the Bot**:
    *   Go to the **OAuth2** tab -> **URL Generator**.
    *   Select scopes: `bot`.
    *   Select bot permissions: `Send Messages`, `Read Messages/View Channels`, `Read Message History`.
    *   Copy the generated URL and open it to invite the bot to your server.

## Implementation

### Step 1: Install Dependencies

Install the Discord.js library:

```bash
npm install discord.js
```

### Step 2: Add Generic Message Storage

We need to update the database handler to store messages from sources other than WhatsApp.

Read `src/db.ts` and add this function (export it):

```typescript
export function storeGenericMessage(
  id: string,
  chatJid: string,
  sender: string,
  senderName: string,
  content: string,
  timestamp: string,
  isFromMe: boolean
): void {
  db.prepare(`INSERT OR REPLACE INTO messages (id, chat_jid, sender, sender_name, content, timestamp, is_from_me) VALUES (?, ?, ?, ?, ?, ?, ?)`)
    .run(id, chatJid, sender, senderName, content, timestamp, isFromMe ? 1 : 0);
}
```

### Step 3: Create Discord Client

Create a new file `src/discord-client.ts`:

```typescript
import { Client, GatewayIntentBits, ChannelType, TextChannel, Message } from 'discord.js';
import pino from 'pino';
import { NewMessage } from './types.js';

const logger = pino({
  level: process.env.LOG_LEVEL || 'info',
  transport: { target: 'pino-pretty', options: { colorize: true } }
});

export let discordClient: Client;

export async function initDiscord(
  token: string,
  onMessage: (msg: NewMessage) => Promise<void>
): Promise<void> {
  discordClient = new Client({
    intents: [
      GatewayIntentBits.Guilds,
      GatewayIntentBits.GuildMessages,
      GatewayIntentBits.MessageContent,
    ]
  });

  discordClient.on('ready', () => {
    logger.info(`Logged in as ${discordClient.user?.tag}!`);
  });

  discordClient.on('messageCreate', async (message: Message) => {
    if (message.author.bot) return;

    // Convert to NewMessage
    // We prefix IDs with 'discord:' to distinguish from WhatsApp
    const newMessage: NewMessage = {
      id: message.id,
      chat_jid: `discord:${message.channelId}`,
      sender: `discord:${message.author.id}`,
      sender_name: message.author.username,
      content: message.content,
      timestamp: message.createdAt.toISOString()
    };

    await onMessage(newMessage);
  });

  await discordClient.login(token);
}

export async function sendDiscordMessage(channelId: string, text: string): Promise<void> {
  if (!discordClient) return;
  try {
    const channel = await discordClient.channels.fetch(channelId);
    if (channel?.isTextBased()) {
       await (channel as TextChannel).send(text);
       logger.info({ channelId, length: text.length }, 'Discord message sent');
    }
  } catch (err) {
    logger.error({ channelId, err }, 'Failed to send Discord message');
  }
}

export async function setDiscordTyping(channelId: string): Promise<void> {
   if (!discordClient) return;
   try {
     const channel = await discordClient.channels.fetch(channelId);
     if (channel?.isTextBased()) {
       await (channel as TextChannel).sendTyping();
     }
   } catch (err) {
      // ignore
   }
}

export async function getDiscordChannels(): Promise<{jid: string, name: string}[]> {
    if (!discordClient) return [];
    const channels: {jid: string, name: string}[] = [];

    for (const guild of discordClient.guilds.cache.values()) {
        try {
            const guildChannels = await guild.channels.fetch();
            for (const channel of guildChannels.values()) {
                if (channel && channel.isTextBased()) {
                    channels.push({
                        jid: `discord:${channel.id}`,
                        name: `#${channel.name} (${guild.name})`
                    });
                }
            }
        } catch (err) {
            logger.warn({ guild: guild.name, err }, 'Failed to fetch channels for guild');
        }
    }
    return channels;
}
```

### Step 4: Integrate into Main App

Now modify `src/index.ts` to use the Discord client.

**1. Add Imports**

Add these imports at the top:

```typescript
import { initDiscord, sendDiscordMessage, setDiscordTyping, getDiscordChannels } from './discord-client.js';
import { storeGenericMessage } from './db.js';
```

**2. Modify `setTyping`**

Update `setTyping` to handle Discord channels:

```typescript
async function setTyping(jid: string, isTyping: boolean): Promise<void> {
  try {
    if (jid.startsWith('discord:')) {
      if (isTyping) await setDiscordTyping(jid.split(':')[1]);
      return;
    }
    await sock.sendPresenceUpdate(isTyping ? 'composing' : 'paused', jid);
  } catch (err) {
    logger.debug({ jid, err }, 'Failed to update typing status');
  }
}
```

**3. Modify `sendMessage`**

Update `sendMessage` to handle Discord channels:

```typescript
async function sendMessage(jid: string, text: string): Promise<void> {
  try {
    if (jid.startsWith('discord:')) {
      await sendDiscordMessage(jid.split(':')[1], text);
      return;
    }
    await sock.sendMessage(jid, { text });
    logger.info({ jid, length: text.length }, 'Message sent');
  } catch (err) {
    logger.error({ jid, err }, 'Failed to send message');
  }
}
```

**4. Modify `syncGroupMetadata`**

Update `syncGroupMetadata` to also fetch Discord channels:

```typescript
async function syncGroupMetadata(force = false): Promise<void> {
  // ... existing check logic ...

  try {
    // WhatsApp sync
    if (sock) {
        logger.info('Syncing group metadata from WhatsApp...');
        const groups = await sock.groupFetchAllParticipating();
        // ... existing WhatsApp sync loop ...
    }

    // Discord sync
    if (process.env.DISCORD_TOKEN) {
        logger.info('Syncing channels from Discord...');
        const channels = await getDiscordChannels();
        for (const channel of channels) {
            updateChatName(channel.jid, channel.name);
        }
    }

    setLastGroupSync();
    logger.info('Metadata synced');
  } catch (err) {
    logger.error({ err }, 'Failed to sync group metadata');
  }
}
```

**5. Allow Discord Groups in `getAvailableGroups`**

Update the filter in `getAvailableGroups` to include Discord JIDs:

```typescript
  return chats
    .filter(c => c.jid !== '__group_sync__' && (c.jid.endsWith('@g.us') || c.jid.startsWith('discord:')))
```

**6. Initialize Discord in `main`**

Add the Discord initialization to the `main` function. Find `main()` and update it:

```typescript
async function main(): Promise<void> {
  ensureContainerSystemRunning();
  initDatabase();
  logger.info('Database initialized');
  loadState();

  if (process.env.DISCORD_TOKEN) {
    await initDiscord(process.env.DISCORD_TOKEN, async (msg) => {
      // Store metadata and message
      storeChatMetadata(msg.chat_jid, msg.timestamp);

      // Store message content
      if (registeredGroups[msg.chat_jid]) {
        storeGenericMessage(
            msg.id,
            msg.chat_jid,
            msg.sender,
            msg.sender_name,
            msg.content,
            msg.timestamp,
            false // isFromMe
        );
      }

      await processMessage(msg);

      // Update state
      lastTimestamp = msg.timestamp;
      saveState();
    });
    logger.info('Discord client initialized');
  } else {
    logger.info('No DISCORD_TOKEN provided, skipping Discord init');
  }

  // Check if we should connect WhatsApp (only if not replacing, or if desired)
  // For "add alongside", we keep this.
  await connectWhatsApp();
}
```

### Step 5: Configuration

Add your Discord token to the environment. Since NanoClaw doesn't use a `.env` file by default (it relies on how you run it or `config-examples`), you can start it with:

```bash
export DISCORD_TOKEN=your_token_here
npm start
```

Or ask Claude to add a `.env` file and `dotenv` support if you prefer.

### Step 6: Registering a Discord Channel

Once running, you need to register a Discord channel for the agent to use it.

1.  Start the bot.
2.  Send a message in the desired Discord channel to ensure it's "seen" and metadata is synced (or wait for the initial sync).
3.  From your **Main Channel** (WhatsApp self-chat), run:
    ```
    /register_group
    ```
    (Note: You might need to construct the `register_group` IPC payload manually if there isn't a CLI command for it yet, OR just edit `data/registered_groups.json` directly).

    ** Easier way:**

    From the **Main Channel**, say:
    > "Register the Discord channel named '#general' with folder 'general' and trigger '@Andy'"

    If the agent has the `manage_groups` tool (which it might via `bash`), it can do it.

    **Manual Registration:**

    Find the Discord Channel ID (enable Developer Mode in Discord -> Right click channel -> Copy ID).
    Run this tool call (via Claude) or edit `data/registered_groups.json`:

    ```json
    {
      "discord:CHANNEL_ID": {
        "name": "#general",
        "folder": "discord_general",
        "trigger": "@Andy",
        "added_at": "..."
      }
    }
    ```

    Then restart NanoClaw.

## Verification

1.  Run `npm run build`.
2.  Run `export DISCORD_TOKEN=... && npm start`.
3.  Verify logs show "Logged in as ...".
4.  Send a message in Discord. Verify it appears in logs.
5.  If registered, verify the agent responds.

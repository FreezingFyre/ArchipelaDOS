# Broadcasting

[Back to README](../README.md)

The bot can broadcast messages from the Archipelago multiworld into one or more Discord channels in real time. Broadcasts are configured per-channel, allowing fine-grained control over which types of messages appear where. For example, you could have a "spoiler-free" channel that only shows join/leave and goal events, and a full-detail channel that shows all item sends.

## Configuration

Broadcast channels are configured via the `discord_broadcast_channels` field in `config.yaml`. Each entry maps a Discord channel or thread to a list of broadcast categories. Channels in this mapping can be specified by name or ID. Threads can be specified by the channel/thread names separated by `@`, or by ID as well. Additionally, broadcasts can be configured to whatever channel `!room connect` was called from by using `CONNECT_CHANNEL` in place of a channel name. As an example:

```yaml
discord_broadcast_channels: {
    archipelago-full: ["everything"],
    archipelago-important: ["progression_items", "death_links", "goal_reached"],
    CONNECT_CHANNEL: ["trap_items"]
}
```

## Broadcast categories

The following categories can be used to control what is broadcast to each channel:

| Category | Description |
|-|-|
| `progression_items` | Item sends classified as progression |
| `useful_items`      | Item sends classified as useful (includes progression) |
| `all_items`         | All item sends (includes useful and progression, excludes traps) |
| `trap_items`        | Trap item sends |
| `subscribed_items`  | Items for which users have subscribed |
| `death_links`       | Death link messages |
| `join_leave`        | Player join and leave messages |
| `player_chat`       | Messages sent by players in the Archipelago chat |
| `server_chat`       | Messages sent by the Archipelago server |
| `goal_reached`      | Notifications when a player reaches their goal |
| `slot_released`     | Notifications when a player's remaining items are manually released |
| `room_completed`    | Notification when all players have reached their goal or been manually released |
| `admin_alerts`      | Alerts related to bot status, like when it disconnects unexpectedly |
| `everything`        | All messages |
| `everything_quiet`  | All messages without @mentioning users for subscribed items |

Only one of `progression_items`, `useful_items`, or `all_items` may be specified per channel. These are hierarchical filters; `useful_items` includes progression items, and `all_items` includes both.

## Message specifics

### Item sends

When an item is sent from one slot to another, the bot broadcasts a message indicating the sender, receiver, item name, and location. Users who have subscribed to the item (via `!subscribe`) will be @mentioned in the message if the channel is configured with `subscribed_items`. Regardless of whether item sends are broadcast, the full history of item sends is available for users to query with the `!replay` command.

### Death links

When a death link is triggered in the multiworld, the bot can broadcast a message featuring the slot/player who died. Custom death link messages can be configured via the `death_link_messages_path` option in `config.yaml`. This file should contain one message per line, each generally including a `{player}` token that will be replaced with the dying slot's name.

It's also possible to denote messages that should specifically be used when the bot triggers a death link via the `!deathlink` and `!deathpoll` commands. These lines should start with `BOT_DEATHLINK:` or `BOT_DEATHPOLL:`, and the `{player}` token is optional for them. If no messages for `!deathlink`/`!deathpoll` are specified, those death links will pull from the normal pool of messages. For example, this file could contain:

```
{player} made like a tree and got the hell out of there.
{player} was squished into a {player} sandwich.
{player} died of dysentery.
BOT_DEATHLINK: ArchipelaDOS gave the thumbs-down.
BOT_DEATHPOLL: The judgement was decisive, and the justice is swift.
```

If no custom messages file is provided, the default message `{player} has triggered a death link` is used.

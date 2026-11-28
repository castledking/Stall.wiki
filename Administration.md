# Administration

## What operators can do

Players with `stall.admin` (operators by default) can manage every shop:

- Sneak and right-click any shop with empty hands to edit its offers.
- Break any shop, or look at it and run `/stall remove`. Its token goes back to its owner.
- `/stall list <player>` lists a player's shops.
- `/stall admin give <player> [amount]` hands out tokens.
- `/stall admin max <limit|offers> <set|add|take> <player> <amount>` manages player shop limits or maximum offer overrides.
- `/stall admin max <limit|offers> reset <player>` clears custom overrides and falls back to permissions/defaults.
- `/stall admin reload` reloads `config.yml` and `lang.yml`.

A plain right-click still opens someone else's shop as a buyer, so operators don't reach a shop's stock by accident.

## Configuration and messages

Stall creates `config.yml` and `lang.yml` on startup (`plugins/Stall/` on Spigot, Paper, Purpur and Folia; `config/stall/` on Fabric). Run `/stall admin reload` after editing either file to apply changes live.

When Stall updates and adds new settings or message keys, its version manager (`config-version`) automatically merges your existing values into the new template on startup or reload, runs any key migrations, and saves the previous file alongside it as `config.yml.bak` or `lang.yml.bak`.

### `config.yml`

- **`shops.default-limit`** (`3`) and **`shops.max-limit-tier`** (`100`): how many shops a player can own without a `stall.limit.<n>` permission, and the highest `stall.limit.<n>` tier checked.
- **`shops.max-offers`** (`6`): maximum offers per shop (1 to 6, one menu row per offer).
- **`shops.offer-remove-cooldown-ticks`** (`15`): minimum ticks between the first and second `Q` press when removing an offer in the owner menu (`15` = 0.75s, preventing held-key deletes). Set to `0` for instant confirmation on the second `Q` press while keeping the two-press confirm flow.
- **`shops.containers.*`**: enable or disable `barrels`, `chests`, `trapped-chests`, `shulker-boxes`, `double-chests`, `large-barrels` and `large-shulkers`.
- **`shops.disabled-worlds`**: list of worlds where new shops cannot be created (by world name or dimension id, such as `world`, `world_the_end` or `minecraft:the_end`). Existing shops in those worlds keep working.
- **`shops.custom-blocks`**: custom block and model mappings from **CraftEngine**, **Nexo**, or **Oraxen** supported as shop blocks. Key is the custom block/model ID (e.g. `market_stall` or `nexo:stall`). Configurable properties per entry include `size` (9, 18, 27, 36, 45, or 54 slots) and `title` (custom title displayed in the stock view).
- **`protection.*`**: toggles for `explosions`, `hopper-extract` and `hopper-insert`.
- **`trades.*`**: `buy-cooldown-ticks` (`4`), `notify-owner` (`false`, tells online shop owners in chat when someone buys from their shop) and `menu-refresh-ticks` (`20`).
- **`commands.aliases`** (`[]`): list or single string of command aliases for `/stall` (for example `["shop", "market"]` or `"shop"`). `/stall` is always registered alongside your aliases.
- **`tokens.*`**: `item` (`"paper"`, or e.g. `"player_head"`), `custom-model-data` (`0`), `skull-texture` (`""`, dev 64-bit base64 texture string from minecraft-heads.com, hex texture hash, or texture URL on `PLAYER_HEAD`), `max-per-command` (`64`), `consume-in-creative` (`false`) and `glint` (`true`).
- **`menu.icons.*`**: customizable item materials for shop menu elements (`empty-cost-slot`, `empty-reward-slot`, `remove-button`, `status-available`, `status-out-of-stock`, `status-cannot-afford`, `status-inventory-full`, `status-shop-full`, `status-incomplete`, `status-unavailable`, `status-new-offer`, `buy-available`, and `buy-unavailable`). Any vanilla item id can be configured; invalid names cleanly fall back to defaults.

### `lang.yml`

Every chat message, command output, trade failure notice, token name and lore, container word, and menu title, button and lore line lives in `lang.yml`:

- Use `&` codes (`&a`, `&c`, `&6`, `&7`, `&e`, `&f`, `&l`, `&o`, `&r`) or hex colors (`&#RRGGBB`).
- Set `prefix` to put a tag in front of every chat message (for example `"&6[Stall] &r"`). A message with several lines gets it on each line.
- Set any chat message to `""` to silence it completely.
- Any chat message can be a list instead of one line, to send several lines.
- `shops.token-hint` is sent when a player right-clicks with a Stall token at air or at a block that can't become a shop, at most once every 3 seconds. By default it's two lines saying what the token is for; set it to `""` to turn it off.

Players can turn off two kinds of message for themselves with `/stall messages`: the confirmation after each of their purchases (`trades.complete`), and the message about a sale from one of their shops (`trades.owner-sold`, only sent when `trades.notify-owner` is `true`). Their choices are kept in `player-settings.json`. Failed trades are always explained.

## Shop limits and max offers

Shop limits are permission tiers, `stall.limit.0` to `stall.limit.100`, plus `stall.limit.unlimited`. The default is 3.
Maximum offers can also be granted via permission tiers `stall.offers.1` to `stall.offers.6` (default is 6).

Admins can also set per-player overrides directly using:
- `/stall admin max <limit|offers> <set|add|take> <player> <amount>`
- `/stall admin max <limit|offers> reset <player>`

Overrides take precedence over permission tiers and persist in `overrides.json`, beside `config.yml`. When Vault is present on Paper, Stall also cleans up old numbered permission nodes (`stall.limit.<n>` or `stall.offers.<n>`) and sets the new permission tier automatically so player permissions remain in sync across permission plugins.

## Tokens from removed shops

Removing a shop gives its token back:

| How the shop was removed | Where the token goes |
| --- | --- |
| Its owner broke the container | Dropped where it was broken, with the container's contents. |
| Removed by the owner or an operator, owner online | Into the owner's inventory. If someone else removed the shop, the owner is told. |
| Removed by an operator, owner offline | Saved for the owner. They're told when they join and collect it with `/stall reclaim`. |
| Its container disappeared or carries another shop's marker | Saved for `/stall reclaim`, whether the owner is online or offline. |
| The shop was made in creative mode | No token, because none was used. |

Tokens waiting for `/stall reclaim` are kept in `<world>/stall/returns.json`.

## Paused shops

When a shop is made, its container is marked with the shop's id; a double chest carries the mark on the half at the shop's location. A shop only trades while the container at its spot carries that mark. If it doesn't, for example because the container was replaced by another plugin, a world edit or a command, the shop pauses instead of selling whatever is in the new one:

- Buyers are told the shop is paused, and the container stays shut to them.
- Hoppers are still kept out.
- Its owner, or an operator, sneaks and right-clicks it with empty hands to start it again. This goes through claim protection, so a player who has lost access to the spot can't restart a shop there.

If a loaded shop's container is gone, or its marker belongs to a different shop, Stall removes the old record and queues its consumed token for `/stall reclaim`. This runs on chunk load, interaction and a sweep every ten seconds. Unloaded chunks and missing worlds are left alone. An unmarked replacement container stays paused and can still be reactivated, even if it's a different kind: a barrel shop replaced by a chest becomes a chest shop.

## Data files

```
<world>/stall/
  shops/<shop id>.json       one file per shop: its owner, location and offers
  shops/_broken/             files that couldn't be loaded, moved aside instead of deleted
  shops/_orphaned/           removed shop records kept for recovery
  custom_stock/<shop id>.json stock contents for custom blocks (Nexo/Oraxen/CraftEngine)
  returns.json               tokens waiting for /stall reclaim
```

Beside `config.yml` and `lang.yml` (`plugins/Stall/` on Spigot, Paper, Purpur and Folia; `config/stall/` on Fabric):

```
  overrides.json             per-player shop limit and offer overrides from /stall admin max
  player-settings.json       the messages each player turned off with /stall messages
```

If `player-settings.json` can't be read, Stall moves it aside as `player-settings.json.broken-<time>`, logs a warning and starts with everyone's messages on, rather than overwriting it.

- `returns.json` also remembers which orphaned shop IDs were refunded, even after their tokens were claimed. This prevents a leftover shop file from generating a second refund after a crash.
- Files are written in the background, and each write replaces the old file in one step, so a crash mid-save never leaves a half-written shop.
- A file Stall can't read is moved to `shops/_broken/` and logged, instead of being deleted. The shop is skipped until the file is fixed and moved back.
- A file written by a newer version of Stall is left alone, neither loaded nor overwritten, so downgrading doesn't destroy anything.
- An offer whose items can't be loaded, for example an item from a mod that was removed, is kept in the file rather than dropped. The rest of the shop loads normally.

Back up the world and you've backed up its shops. Restoring a backup restores the shops and their containers together.

## Large barrels

A large barrel's 27 extra slots are saved on the barrel itself, as block data written with the chunk, not in a Stall file. A world backup or rollback includes both the barrel's own contents and its extra slots. Spigot/Paper writes owner-menu changes back within a tick, and also on trades, view close and chunk unload. A crash still follows the server's normal save timing; Stall does not make player inventories and world saves one durable transaction.

Vanilla doesn't know about them, which has some consequences:

- Hoppers and comparators only see the barrel's own 27 slots.
- `/stall remove` refuses a large barrel whose extra slots hold anything, because an ordinary barrel can't keep them. Empty them first, or break the barrel, which drops them like the rest of its contents.
- Replacing the barrel with a command or a world editor deletes its extra slots, just as it deletes the barrel's own items.
- **Empty large barrels' extra slots before removing Stall from a server, or moving the world between Fabric and Spigot/Paper.** Without Stall, nothing can open them; Spigot and Paper keep them if Stall comes back, but Fabric and Spigot/Paper each store block data their own way, so a move between them loses them.

## Moving a world between Paper and Fabric

Spigot, Paper and Fabric use the same shop files, and items are saved in the same format on all three, so a world's shops and offers carry across. Item data from older Minecraft versions is upgraded on load.

Spigot, Paper, Purpur and Folia share their container marks. Moving between those servers preserves the marks. Fabric uses its own marks, so a move between Fabric and any of those servers drops the other's marks. After a move, every shop loads paused. Each owner, or an operator, sneaks and right-clicks each shop with empty hands to start it again.

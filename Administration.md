# Administration

## What operators can do

Players with `stall.admin` (operators by default) can manage every shop:

- Sneak and right-click any shop with empty hands to edit its offers.
- Break any shop, or look at it and run `/stall remove`. Its token goes back to its owner.
- `/stall list <player>` lists a player's shops.
- `/stall admin give <player> [amount]` hands out tokens.

A plain right-click still opens someone else's shop as a buyer, so operators don't reach a shop's stock by accident.

## Shop limits

Shop limits are permission tiers, `stall.limit.0` to `stall.limit.100`, plus `stall.limit.unlimited`. The default is 3. See [Commands and permissions](Commands-and-Permissions#shop-limits-with-luckperms) for LuckPerms examples.

## Tokens from removed shops

Removing a shop gives its token back:

| How the shop was removed | Where the token goes |
| --- | --- |
| Its owner broke the barrel | Dropped where the barrel was, with the barrel's contents. |
| Removed by the owner or an operator, owner online | Into the owner's inventory. If someone else removed the shop, the owner is told. |
| Removed by an operator, owner offline | Saved for the owner. They're told when they join and collect it with `/stall reclaim`. |
| Its container disappeared or carries another shop's marker | Saved for `/stall reclaim`, whether the owner is online or offline. |
| The shop was made in creative mode | No token, because none was used. |

Tokens waiting for `/stall reclaim` are kept in `<world>/stall/returns.json`.

## Paused shops

When a shop is made, its barrel is marked with the shop's id. A shop only trades while the barrel at its spot carries that mark. If it doesn't, for example because the barrel was replaced by another plugin, a world edit or a command, the shop pauses instead of selling whatever is in the new barrel:

- Buyers are told the shop is paused, and the barrel stays shut to them.
- Hoppers are still kept out.
- Its owner, or an operator, sneaks and right-clicks it with empty hands to start it again. This goes through claim protection, so a player who has lost access to the spot can't restart a shop there.

If a loaded shop's barrel is gone, or its marker belongs to a different shop, Stall removes the old record and queues its consumed token for `/stall reclaim`. This runs on chunk load, interaction and a sweep every ten seconds. Unloaded chunks and missing worlds are left alone. An unmarked replacement barrel stays paused and can still be reactivated.

## Data files

```
<world>/stall/
  shops/<shop id>.json   one file per shop: its owner, location and offers
  shops/_broken/         files that couldn't be loaded, moved aside instead of deleted
  shops/_orphaned/       removed shop records kept for recovery
  returns.json           tokens waiting for /stall reclaim
```

- `returns.json` also remembers which orphaned shop IDs were refunded, even after their tokens were claimed. This prevents a leftover shop file from generating a second refund after a crash.
- Files are written in the background, and each write replaces the old file in one step, so a crash mid-save never leaves a half-written shop.
- A file Stall can't read is moved to `shops/_broken/` and logged, instead of being deleted. The shop is skipped until the file is fixed and moved back.
- A file written by a newer version of Stall is left alone, neither loaded nor overwritten, so downgrading doesn't destroy anything.
- An offer whose items can't be loaded, for example an item from a mod that was removed, is kept in the file rather than dropped. The rest of the shop loads normally.

Back up the world and you've backed up its shops. Restoring a backup restores the shops and their barrels together.

## Moving a world between Paper and Fabric

Spigot, Paper and Fabric use the same shop files, and items are saved in the same format on all three, so a world's shops and offers carry across. Item data from older Minecraft versions is upgraded on load.

Spigot, Paper, Purpur and Folia share their barrel marks. Moving between those servers preserves the marks. Fabric uses its own marks, so a move between Fabric and any of those servers drops the other's marks. After a move, every shop loads paused. Each owner, or an operator, sneaks and right-clicks each shop with empty hands to start it again.

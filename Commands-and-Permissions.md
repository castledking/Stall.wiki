# Commands and permissions

## Commands

| Command | What it does | Permission |
| --- | --- | --- |
| `/stall` | Show how shops work and these commands. | |
| `/stall token [amount]` | Get Stall tokens, up to 64 at once. | `stall.token` |
| `/stall list` | List your shops and your shop limit. | |
| `/stall list <player>` | List another player's shops. | `stall.admin` |
| `/stall info` | Show the owner and offers of the shop you're looking at. | |
| `/stall remove` | Remove the shop you're looking at and give its token back to its owner. | owner or `stall.admin` |
| `/stall reclaim` | Collect tokens from shops removed while you were offline. | |
| `/stall preview` | Toggle seeing your own shops the way buyers do. | |
| `/stall messages` | Turn your purchase and sale messages off, or back on if both are off. | |
| `/stall messages purchases` | Turn the message after each of your purchases off or back on. | |
| `/stall messages sales` | Turn the messages about sales from your shops off or back on. | |
| `/stall admin give <player> [amount]` | Give a player Stall tokens. | `stall.admin` |
| `/stall admin max <limit\|offers> <set\|add\|take> <player> <amount>` | Set, add to, or take from a player's shop limit or max offers override. | `stall.admin` |
| `/stall admin max <limit\|offers> reset <player>` | Reset a player's shop limit or max offers override back to defaults/permissions. | `stall.admin` |
| `/stall admin reload` | Reload `config.yml` and `lang.yml`. | `stall.admin` |

Custom aliases (such as `/shop` or `/market`) can be configured in `config.yml` under `commands.aliases`. When run through an alias, help and usage text automatically adapt to show the alias used. On Fabric 26.4.x, restart the server after changing aliases.

## Permissions

| Permission | Default | What it allows |
| --- | --- | --- |
| `stall.use` | everyone | Open shops and buy from them. |
| `stall.create` | everyone | Turn a barrel, chest or shulker box into a shop with a token. |
| `stall.token` | everyone | Use `/stall token`. |
| `stall.limit.<n>` | none | Own up to `n` shops, from 0 to 100. The highest tier you have wins. |
| `stall.limit.unlimited` | operators | Own any number of shops. |
| `stall.offers.<n>` | none | Have up to `n` offers per shop (1 to 6). Overrides server default. |
| `stall.barrel.large` | none | Barrel shops hold 54 slots of stock instead of 27. See [Large barrels](Running-a-Shop#large-barrels). |
| `stall.shulker.large` | none | Shulker box shops hold 54 slots of stock instead of 27. |
| `stall.admin` | operators | Edit, break and remove any shop, list anyone's shops, and use `/stall admin`. |

Players with no `stall.limit` tier can own 3 shops by default (configurable via `shops.default-limit` in `config.yml`, with `shops.max-limit-tier` controlling the highest tier checked). On Fabric, "operators" means permission level 2 or higher.

## Shop limits with LuckPerms

Limits are permission tiers, so give each group the tier it should have:

```
/lp group default permission set stall.limit.2 true
/lp group vip permission set stall.limit.5 true
/lp group staff permission set stall.limit.unlimited true
```

A player in several groups gets the highest tier among them. Limits only stop new shops: a player who drops to a lower limit keeps the shops they already own.

### Overrides via `/stall admin max`

Admins can set, increment, or decrement limits and offer caps without touching permissions files:

```
/stall admin max limit set Steve 10
/stall admin max limit add Steve 2
/stall admin max limit take Steve 1
/stall admin max limit reset Steve

/stall admin max offers set Steve 4
/stall admin max offers reset Steve
```

Overrides take precedence over permission tiers and persist in `overrides.json`, beside `config.yml` (`plugins/Stall/` on Spigot, Paper and Folia; `config/stall/` on Fabric). When Vault is installed, Stall automatically synchronizes player permissions by unsetting outdated `stall.limit.<n>` / `stall.offers.<n>` nodes and applying the newly calculated tier.

To stop tokens being free, take `stall.token` away and hand tokens out with `/stall admin give` instead:

```
/lp group default permission set stall.token false
```

## Large barrels and shulker boxes as perks

`stall.barrel.large` and `stall.shulker.large` are off for everyone, operators included, so they can be handed out like rank perks:

```
/lp group vip permission set stall.barrel.large true
/lp group vip permission set stall.shulker.large true
```

A player's existing barrel or shulker box shops grow the next time they open them. Taking the permission away doesn't shrink an existing large container back, so nothing in its extra slots is ever stranded. When a shulker shop is broken, all stock drops on the ground, the token is returned, and an empty shulker box drops.

## Fabric

On Fabric, Stall checks the same permissions through Fabric API's permission API, and LuckPerms nodes are written exactly as on Paper. Without a permissions mod, the defaults in the table above apply.

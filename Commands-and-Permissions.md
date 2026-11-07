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
| `/stall admin give <player> [amount]` | Give a player Stall tokens. | `stall.admin` |
| `/stall admin reload` | Reload `config.yml` and `lang.yml`. | `stall.admin` |

## Permissions

| Permission | Default | What it allows |
| --- | --- | --- |
| `stall.use` | everyone | Open shops and buy from them. |
| `stall.create` | everyone | Turn a barrel or chest into a shop with a token. |
| `stall.token` | everyone | Use `/stall token`. |
| `stall.limit.<n>` | none | Own up to `n` shops, from 0 to 100. The highest tier you have wins. |
| `stall.limit.unlimited` | operators | Own any number of shops. |
| `stall.barrel.large` | none | Barrel shops hold 54 slots of stock instead of 27. See [Large barrels](Running-a-Shop#large-barrels). |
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

To stop tokens being free, take `stall.token` away and hand tokens out with `/stall admin give` instead:

```
/lp group default permission set stall.token false
```

## Large barrels as a perk

`stall.barrel.large` is off for everyone, operators included, so it can be handed out like a rank perk:

```
/lp group vip permission set stall.barrel.large true
```

A player's existing barrel shops grow the next time they open them. Taking the permission away doesn't shrink a large barrel back, so nothing in its extra slots is ever stranded.

## Fabric

On Fabric, Stall checks the same permissions through Fabric API's permission API, and LuckPerms nodes are written exactly as on Paper. Without a permissions mod, the defaults in the table above apply.

# Running a shop

## Get a token

A Stall token is a piece of paper named **Stall Token**. Get one with `/stall token`, or `/stall token <amount>` for up to 64 at once. An operator can also hand them out with `/stall admin give <player> [amount]`.

Right-clicking with a token at air, or at a block that can't become a shop, reminds you what it's for.

## Make a shop

Right-click a barrel, chest, trapped chest or shulker box with the token. It becomes your shop and the token is used up. In creative mode it isn't used up.

- You can only make a shop where you could open the container anyway, so claims from GriefPrevention and other protection plugins and mods decide where shops can go.
- Each player can own a limited number of shops, 3 unless the server says otherwise. `/stall list` shows your shops and your limit.
- Copper chests can't be shops, because copper golems take items out of them.

### Double chests

A double chest is one shop with 54 slots of stock. Use the token on either half of a double chest, or make a single chest a shop and join a second chest onto it later; either way the shop covers both halves.

Only you, or an operator, can join a chest onto your chest shop. Other players must place a separate chest. Fabric keeps it single automatically; Spigot/Paper refuses a joining placement, so sneak while placing it to keep it separate.

### Custom blocks and furniture models

Servers running **CraftEngine**, **Nexo**, or **Oraxen** can configure custom decorative models (such as market stalls, display pedestals, or custom shop counters) as shop containers in `config.yml` under `shops.custom-blocks`.

Each custom block model can specify its own stock size (from 9 up to 54 slots) and custom inventory title. When created, clicking the custom model with a Stall token transforms it into a functioning player shop just like a vanilla container.

### Large barrels and shulker boxes

If you have the `stall.barrel.large` or `stall.shulker.large` permission, your barrel or shulker box shops hold 54 slots of stock instead of 27. Right-clicking one opens a 54-slot view: the container's own 27 slots on top, and 27 extra slots below. Buyers' trades use all of them.

Shops you made before getting the permission grow the next time you open them, and large containers stay large even if you lose the permission, so nothing in their extra slots is ever stranded. The extra slots are saved on the block itself, so a world backup keeps them together with the shop.

Breaking a shulker box shop drops all of its stock onto the ground (including extra slots if large), returns the Stall token, and drops an empty shulker box so items are never hidden away inside an inventory-carried shop.

## Stock it

Right-click your shop as usual and put your stock in it. Payments from buyers land in the same container, so this is also where you collect them.

Hoppers can feed a shop, but they can't pull anything out of it. Hoppers only reach a large barrel's own 27 slots, not its extra ones.

## Set up offers

Sneak and right-click your shop with **both hands empty** to open the offer editor. Each row is one offer:

| Slot | What it is |
| --- | --- |
| First | The remove button. Press Q on it, then Q again, to remove the offer. Any other click cancels. |
| Second and third | What buyers pay: up to two items. |
| Fourth | The offer's status. |
| Fifth, sixth and seventh | What buyers get: up to three items. |

Items in the editor are copies: putting an item in doesn't take it from your inventory, and taking it out doesn't give you one. Nothing you do in the editor can lose or duplicate an item.

| Click on an item slot | What it does |
| --- | --- |
| Left-click with an item | Put that whole stack in, or add it if the slot already holds the same item. |
| Right-click with an item | Put one in, or add one. |
| Left-click / right-click | One more / one fewer. |
| Shift-left / shift-right-click | A stack more / a stack fewer. Never below one. |
| Q | Take the item out. |

Each slot holds up to one stack of its item: 64 of most items, 16 ender pearls, one sword. Adding to a full slot carries on in the first of the side's other slots that is empty or holds the same item. So buyers pay up to two stacks, 128 of most items, and get up to three, 192.

To add an offer, click an item into the empty row below your last offer. A shop can have up to six offers. An offer whose items are all taken out is removed.

Buyers only see an offer once it has at least one item on each side.

Item data counts. An enchanted, renamed or damaged item is a different item from a plain one, both in your offer and in your stock.

## Check it like a buyer

`/stall preview` toggles preview mode: your own shops open the buyer menu, so you can try your offers. Run it again to go back.

## Sale messages

If the server has turned on sale messages (`trades.notify-owner` in `config.yml`), you're told in chat when someone buys from one of your shops while you're online. Run `/stall messages sales` to stop them, and again to get them back. `/stall messages` on its own turns both your sale messages and your purchase confirmations off, or back on.

## Move or remove a shop

There are two ways to take a shop down, and either way you get its token back to use again:

- **Break the barrel, chest or shulker box.** The token drops with its contents, extra slots included. Breaking either half of a double chest removes the shop.
- **Look at it and run `/stall remove`.** The container stays where it is, with its contents, as an ordinary one. The token goes into your inventory. A large barrel or large shulker box must have its extra slots emptied first, because an ordinary single container can't hold them; breaking it drops them instead.

If an operator removes your shop while you're offline, the token waits for you. You're told when you join; collect it with `/stall reclaim`. A shop made in creative mode gives no token back, because it never used one.

## Paused shops

Every shop's container carries the shop's id. If the container at a shop's spot doesn't, for example because it was replaced, the shop pauses instead of selling whatever is in the new one. Buyers are told it's paused. Sneak and right-click it with empty hands to start it again.

## What other players can't do

Other players can't break your shop or open its container. Operators with `stall.admin` can edit, break and remove any shop, but they open it as buyers do.

Explosions cannot destroy a shop's container or its stock, both halves of a double chest included. Nearby blocks are affected normally.

## Rank rewards and token scarcity

Operators can grant `/lp group <rank> permission set stall.barrel.large true` as a playtime rank perk.
For tokens to be earned rewards, disable `stall.token` for ordinary players; otherwise they can use
`/stall token` freely. Have Scarpet/Carpet or another reward script run `stall admin give <player> <amount>`
from the server console when a player reaches the configured playtime threshold.

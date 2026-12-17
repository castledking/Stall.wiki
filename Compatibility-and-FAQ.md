# Compatibility and FAQ

## Which versions and platforms?

Minecraft 26.1.2, 26.2, 26.3, 26.4 and 26.4.1 on:

- Spigot, Paper, Purpur and Folia (26.1–26.4.1).
- Fabric dedicated servers, with Fabric Loader 0.19.3 or newer and Fabric API.

The same plugin jar runs on Spigot, Paper, Purpur and Folia. Folia support uses the same jar, with region and entity schedulers.

## Do players need to install anything?

No. Stall runs entirely on the server. Players on a matching vanilla client can use every part of it, and there's no resource pack.

## Does it work with GriefPrevention and other claim plugins?

Yes. You can only make a shop where you could open the container anyway, so claims decide where shops can go. Buyers can still use a shop inside a claim they aren't trusted in; that's the point of a shop. The owner always reaches their own stock through the claim's normal rules.

## Can hoppers steal from a shop?

No. Hoppers and hopper minecarts can't pull items out of a shop. They can still push items in, so you can feed a shop from a farm.

## Can a shop be blown up?

No. Explosions leave shop containers and their contents intact, both halves of a double chest included. Nearby blocks are affected normally; the entire explosion is not cancelled.

## Can I use a chest?

Yes. Chests and trapped chests work like barrels, and a double chest is one shop with 54 slots of stock. Copper chests can't be shops, because copper golems take items out of them.

## Can a barrel hold more stock?

Yes, with the `stall.barrel.large` permission: barrel shops then hold 54 slots instead of 27. See [Large barrels](Running-a-Shop#large-barrels) and [Administration](Administration#large-barrels).

## Is there an economy or currency?

No. Every offer is an item trade: up to two items the buyer pays and up to three items they get. Any item can be the currency, such as emeralds, diamonds or something your server makes special.

## Why does an offer say "Out of stock" when the shop has items?

The shop needs everything the offer gives, in the amounts it gives. Hover over the status to see what's missing. Remember that enchantments, names and damage count: a renamed or damaged item in stock doesn't count as the plain item the offer gives.

## Why does an offer say "This shop is full"?

The buyer's payment has to fit in the shop's container. Empty out your earnings to make room.

## Why is my shop paused?

Its container doesn't carry the shop's mark, usually because the container was replaced or the world moved between Paper and Fabric. Sneak and right-click it with empty hands to start it again. See [Administration](Administration#paused-shops).

## Can I limit how many shops each player has?

Yes, with permission tiers such as `stall.limit.5`. See [Commands and permissions](Commands-and-Permissions#shop-limits-with-luckperms).

## Where do I report a bug?

On the [issue tracker](https://github.com/castledking/Stall/issues), or ask on [Discord](https://discord.com/invite/pCKdCX6nYr).

# Compatibility and FAQ

## Which versions and platforms?

Minecraft 26.3 only for now, on:

- Paper and Purpur 26.3.
- Fabric dedicated servers, with Fabric Loader 0.19.3 or newer and Fabric API for 26.3.

Stall uses Paper's API, so it doesn't run on Spigot or CraftBukkit. Folia isn't supported yet.

## Do players need to install anything?

No. Stall runs entirely on the server. Players on an unmodified 26.3 client can use every part of it, and there's no resource pack.

## Does it work with GriefPrevention and other claim plugins?

Yes. You can only make a shop where you could open the barrel anyway, so claims decide where shops can go. Buyers can still use a shop inside a claim they aren't trusted in; that's the point of a shop. The owner always reaches their own stock through the claim's normal rules.

## Can hoppers steal from a shop?

No. Hoppers and hopper minecarts can't pull items out of a shop. They can still push items in, so you can feed a shop from a farm.

## Can a shop be blown up?

Not protected yet. Explosions are handled in a coming version. Until then, keep shops away from creepers and TNT: an explosion destroys the barrel like any other, and the shop's token is lost.

## Can I use a chest?

Not yet. Barrels are the only shop container for now. Single and double chests are planned.

## Is there an economy or currency?

No. Every offer is an item trade: up to two items the buyer pays and up to two items they get. Any item can be the currency, such as emeralds, diamonds or something your server makes special.

## Why does an offer say "Out of stock" when the barrel has items?

The barrel needs everything the offer gives, in the amounts it gives. Hover over the status to see what's missing. Remember that enchantments, names and damage count: a renamed or damaged item in the barrel doesn't count as the plain item the offer gives.

## Why does an offer say "This shop is full"?

The buyer's payment has to fit in the barrel. Empty out your earnings to make room.

## Why is my shop paused?

Its barrel doesn't carry the shop's mark, usually because the barrel was replaced or the world moved between Paper and Fabric. Sneak and right-click it with empty hands to start it again. See [Administration](Administration#paused-shops).

## Can I limit how many shops each player has?

Yes, with permission tiers such as `stall.limit.5`. See [Commands and permissions](Commands-and-Permissions#shop-limits-with-luckperms).

## Where do I report a bug?

On the [issue tracker](https://github.com/castledking/Stall/issues), or ask on [Discord](https://discord.com/invite/pCKdCX6nYr).

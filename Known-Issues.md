# Current
- Diet's main UI improperly adds the decals, and it can't be fixed since there's no asset file for it - it seems like the mod just copies a vanilla UI or something? Not sure.

- Railcraft Reborn's metal rolling JEI tab has all the slots offset by quite a bit. This is due to the JEI tab copying the machine's UI rather than being a separate file (I [reported it](https://github.com/railcraft-reborn/railcraft/issues/307) though, so hopefully it gets fixed).

- Recycler Scrap's UI isn't changed even though I added support for it (the slots are, but not the background - so i guess it uses some code bs to make the UI or some shit, cuz i can't find the asset files anywhere)

- Immersive Engineering's Bottling Machine UI draws the fluid gauge with code (instead of using a fucking asset file like it should ffs), so it'll clash with everything else. The devs also abandoned 1.20.1, so it's probably never getting fixed. I hate it when this happens because it's annoying af and easily avoided/fixed.

<br />

# Fixed

- ~~LaserIO's selected tab button uses the default minecraft colour instead of Stoneborn. I can't fix it (since it's using colour fill, because of course it is lol), but hopefully the UEL version is able to do so (I filed an [issue report](https://github.com/LaserIO-UEL/LaserIO-UEL/issues/105) for it)~~ - fixed in v3.5 if you're running v1.5 or later of the mod.
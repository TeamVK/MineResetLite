[MineResetLite](https://polymart.org/resource/mineresetlite.137)
=============

Lightweight implementation for automatic mine resets.

You can get the latest build from [here](https://polymart.org/resource/mineresetlite.137) or [release](https://github.com/TeamVK/MineResetLite/releases).

## Features

- It supports the latest Minecraft version (26.x) and all previous versions.
- It supports non-cuboid shape mines such as Polygon2D, Cylinder, Ellipsoid in addition to a traditional cuboid.  You can use WorldEdit to specify such complex shape mines.
[Polygon shape Mine](https://youtu.be/71dxuIUpRb4?si=g2oJilb-ZwlAAxyL)

- It works with v6, v7 and new-v7 WorldEdit (including FastAsyncWorldEdit).
- This version also supports 1.13 style block specification, it supports all the following formats:
  - STONE
  - 1
  - STONE:2
  - GRANITE
  - 1:2
  - <custom_block_name_ID> (if you have custom blocks from a plugin like ItemsAdder, you can put the custom block's ID).
- Mines can reset when a percentage of their blocks has been mined, count broken blocks, run commands for
  lucky blocks, and give players potion effects while they are inside (see `/mrl help` for the commands).
- To show mine information on signs or holograms, use PlaceholderAPI. MineResetLite comes with a built-in
  PlaceholderAPI expansion (no separate expansion to install), and its placeholders work with plugins such as
  HolographicExtension, PAPISign (its overview page has an example MineResetLite sign) and DynamicSigns.

## License

MineResetLite was originally written by jjkoletar, who released it under the Apache License 2.0, as stated on
its project page (<https://dev.bukkit.org/projects/mineresetlite>). It is maintained by vk2gpz.

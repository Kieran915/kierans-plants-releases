# Kieran’s Plants

**[Download the latest release](https://github.com/cGq9151218/kierans-plants-releases/releases/latest)** · [All versions](https://github.com/cGq9151218/kierans-plants-releases/releases) · [Report a bug](https://github.com/cGq9151218/kierans-plants-releases/issues)

Grow a row of golden ginkgos along a boulevard or give a single tree room to spread across a park. Kieran’s Plants adds **Japanese maple, Norway spruce, London plane, and ginkgo** to Minecraft Java Edition. Each tree grows around nearby buildings and trees.

## Tree guide

Each plate shows two street trees and four park trees grown from the same set of six seeds. Click an image to see the block heights and seeds at full size. Each grid interval is five blocks. Textures and lighting are illustrative.

[Japanese maple](docs/japanese-maple.png) · [Norway spruce](docs/norway-spruce.png) · [London plane](docs/london-plane.png) · [Ginkgo](docs/ginkgo.png)

![Japanese maple with red foliage and spreading park crowns](docs/japanese-maple.png)

![Norway spruce with tiered evergreen branches](docs/norway-spruce.png)

![London plane with a forked trunk and a broad green crown](docs/london-plane.png)

![Ginkgo with a golden canopy in six forms](docs/ginkgo.png)

## Installation

| Component | Version |
| --- | --- |
| Minecraft Java Edition | 26.3 |
| Fabric Loader | 0.19.0 or later |
| Fabric API | Build for Minecraft 26.3 |
| Java | 25 |

1. Back up your world and close the game.
2. Download the **.jar** from [Releases](https://github.com/cGq9151218/kierans-plants-releases/releases/latest) under **Assets**.
3. Put it in your instance’s `mods` folder with Fabric API. Remove older copies of Kieran’s Plants. The mod is incompatible with `treelib`.
4. Launch the Fabric profile. For multiplayer, install the same version on the server and each client.

## Plant your first tree

Find a sapling in the **Kieran’s Plants** creative tab. You can also craft a ginkgo sapling with one poplar sapling and one yellow dye.

Plant it and right-click with bone meal. Pick **Street** for a raised canopy over a path or **Park** for lower branches and a wider crown. Choose a size. If the tree runs out of room, it may grow smaller or leave the sapling in place.

| Ginkgo form | Height in open ground | Planting tip |
| --- | --- | --- |
| Street · Medium | 14–17 blocks | Leave 8–10 blocks between trees. |
| Street · Large | 22–26 blocks | Leave 10–13 blocks between trees. |
| Park · Small | 9–11 blocks | Try a courtyard with open sky. |
| Park · Medium | 15–18 blocks | Allow about 12 blocks for the crown. |
| Park · Large | 22–26 blocks | Allow about 19 blocks for the crown. |
| Park · Giant | 29–34 blocks | Leave 25 blocks clear on each side and 34 above. |

## Adjust a planting

With command permission, use `/plants again` to regrow the last tree with a new shape, `/plants undo` to undo it, or `/plants remove` to remove the tree you’re looking at.

To reproduce the medium street ginkgo in the preview, stand on flat ground with room to the east and run

```mcfunction
/plants grow ginkgo road medium ~6 ~ ~ yellow 2603
```

## Reporting a bug

[Open an issue](https://github.com/cGq9151218/kierans-plants-releases/issues) with your Minecraft, Fabric Loader, Fabric API, and mod versions. Include the tree species, form, size, and steps to reproduce the problem.

© 2026 Kieran. All rights reserved. Please share the [official release link](https://github.com/cGq9151218/kierans-plants-releases/releases/latest) instead of rehosting the JAR.

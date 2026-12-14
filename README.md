![More Beacon Colors](docs/img/page/title.png)

<p align="center">
  <a href="https://www.curseforge.com/minecraft/mc-mods/more-beacon-colors"><img src="https://img.shields.io/curseforge/dt/1763485?style=flat-square&logo=curseforge&logoColor=white&label=downloads&color=F16436" alt="CurseForge downloads"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/more-beacon-colors/files"><img src="https://img.shields.io/badge/Minecraft-26.1%20--%2026.4-62B47A?style=flat-square" alt="Minecraft 26.1 to 26.4"></a>
  <img src="https://img.shields.io/badge/loaders-Fabric%2C%20Forge%2C%20NeoForge-1E88E5?style=flat-square" alt="Fabric, Forge, NeoForge">
  <img src="https://img.shields.io/badge/side-client%20%2B%20server-8E44AD?style=flat-square" alt="Client and server">
  <img src="https://img.shields.io/badge/Java-25-E76F00?style=flat-square&logo=openjdk&logoColor=white" alt="Java 25">
  <a href="https://www.curseforge.com/minecraft/mc-mods/mycel"><img src="https://img.shields.io/badge/requires-Mycel-F16436?style=flat-square&logo=curseforge&logoColor=white" alt="Requires Mycel"></a>
  <a href="https://wiki.mycelium-gg.org/morebeaconcolors/"><img src="https://img.shields.io/badge/docs-wiki-0A7BBB?style=flat-square" alt="Docs on the wiki"></a>
  <a href="https://github.com/MyCelium-GG/More-Beacon-Colors/blob/main/LICENSE"><img src="https://img.shields.io/github/license/MyCelium-GG/More-Beacon-Colors?style=flat-square&color=F2C14E" alt="License"></a>
</p>

<p align="center">
  <a href="https://wiki.mycelium-gg.org/morebeaconcolors/"><img src="docs/img/page/b-wiki.png" alt="Wiki" height="45"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/mycel"><img src="docs/img/page/b-mycel.png" alt="Get Mycel" height="45"></a>
</p>

![A candy cane beacon beam, red and white stripes rising into the night sky, between rainbow and blue beams](docs/img/page/candy-cane.png)

![What it does](docs/img/page/h-what-it-does.png)

In vanilla you color a beacon beam by stacking stained glass on top of it. With this mod you open the beacon, click the color button and choose any color you like. No glass needed.

You see the beam live while you change it, against a day or night sky. Colors are saved with the world.

![The color menu with a gradient selected and a live beam preview](docs/img/page/menu-gradient.png)

![Styles](docs/img/page/h-styles.png)

- **Solid**: one of 16 dye colors, 8 extra colors, or any color you pick
- **Gradient**: 2 to 16 colors that fade from the bottom to the top
- **Rainbow**: stripes that rise up the beam
- **Color cycle**: the whole beam runs through every color
- **Pulse**: the beam fades between your colors and back
- **Stripes**: bands of your colors move up. Red and white makes a candy cane
- **Aurora**: your colors drift in slow waves, like northern lights

The moving ones have three speeds.

![Presets and sharing](docs/img/page/h-presets-and-sharing.png)

Don't want to build your own? Click a preset: Candy Cane, Christmas Lights, Aurora, Frost, Fire, Ocean, Sunset or Pride. You can copy a beam and paste it onto another beacon, or share its code in chat.

![The color menu with the Presets list open, and Copy and Paste below](docs/img/page/presets.png)

![On servers](docs/img/page/h-on-servers.png)

Every player with the mod sees the colors. Players without it can join as usual and see the normal beam. On a server without the mod you can still color beams, but only you see it.

![How to install](docs/img/page/h-how-to-install.png)

Put More Beacon Colors and Mycel, the small library all our mods use, into your mods folder. On Fabric you also need Fabric API. To share your colors on a server, install it there and in your own game.

- **Minecraft**: 26.1 to 26.4
- **Loaders**: Fabric, Forge and NeoForge
- **Java**: 25
- **Languages**: English, German, Spanish, French, Dutch, Brazilian Portuguese, Russian, Polish, Italian, Japanese, Simplified Chinese

![Settings](docs/img/page/h-settings.png)

The settings are in `config/morebeaconcolors.json`. You can also change them in game: from the mod list, on Fabric with Mod Menu, or with `/mycel set morebeaconcolors`.

| Key | Default | What it does |
| --- | --- | --- |
| `enabled` | `true` | Master switch. On a server, `false` refuses new colors (players get a message). Saved colors are kept. |
| `showButton` | `true` | Show the color button on the beacon screen. Client setting: turn it off if another mod puts something in the same corner. |
| `allowAnimated` | `true` | Allow animated beams: Rainbow, Cycle, Pulse, Stripes and Aurora. Server setting: with `false`, players can still pick solid colors and gradients. |
| `debug` | `false` | Write color changes, syncing and clean-ups to the game log (lines tagged `[debug]`). Handy when reporting a problem; leave it off otherwise. |

![Anonymous stats](docs/img/page/h-anonymous-stats.png)

More Beacon Colors can send anonymous stats and errors in its own code. In your own game a screen asks you first, and nothing is sent before you agree. On servers it is on unless the owner sets `shareStats` and `shareErrors` to `false` in `config/mycel.json`. Nothing is sent on the very first start. [What is sent](https://wiki.mycelium-gg.org/privacy#stats-morebeaconcolors)

Every detail is on the wiki.

<p align="center">
  <a href="https://wiki.mycelium-gg.org/morebeaconcolors/"><img src="docs/img/page/b-wiki.png" alt="Wiki" height="45"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/mycel"><img src="docs/img/page/b-mycel.png" alt="Get Mycel" height="45"></a>
</p>

![More from MyCelium](docs/img/page/h-more-from-mycelium.png)

<p align="center">
  <a href="https://www.curseforge.com/minecraft/mc-mods/colored-nether-portal"><img src="docs/img/page/b-colored-nether-portals.png" alt="Colored Nether Portals" height="45"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/item-highlighter-mod"><img src="docs/img/page/b-itemhighlighter.png" alt="ItemHighlighter" height="45"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/better-pets"><img src="docs/img/page/b-better-pets.png" alt="Better Pets" height="45"></a>
</p>

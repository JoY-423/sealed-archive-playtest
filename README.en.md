<p align="center"><a href="README.md">简体中文</a>　·　<b>English</b></p>

<h1 align="center">Sealed Archive · The Astrolabe Expedition</h1>

<p align="center"><b>M0.18 Public Playtest</b>　|　2D action roguelike · 10 classes · 5 floors</p>

<h2 align="center"><a href="https://joy-423.github.io/sealed-archive-playtest/">▶ Play in your browser</a></h2>

<p align="center">Solo · No installation or sign-in · Simplified Chinese UI<br>Pick a class and click <b>开启远征</b> (Start expedition). For 2–4 player co-op, download the LAN kit below.</p>

<p align="center">
  <a href="https://github.com/JoY-423/sealed-archive-playtest/releases/download/v0.18.0/sealed-archive-m0.18-playtest.zip"><b>Get the solo bundle</b></a>　 · 　<a href="https://github.com/JoY-423/sealed-archive-playtest/releases/download/v0.18.0/sealed-archive-m0.18-solo.zip">Game only</a>　 · 　<a href="https://github.com/JoY-423/sealed-archive-playtest/releases/download/v0.18.0/sealed-archive-m0.18-lan.zip">LAN co-op</a>　 · 　<a href="https://github.com/JoY-423/sealed-archive-playtest/releases/download/v0.18.0/sealed-archive-m0.18-trailer-1080p60.mp4">Download the 40-second trailer</a>
</p>

<p align="center">
  <a href="https://github.com/JoY-423/sealed-archive-playtest/releases/download/v0.18.0/sealed-archive-m0.18-trailer-1080p60.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="media/cover.jpg">
      <img src="media/trailer.webp" width="768" alt="The astrolabe turns, a wax seal opens, and the Knight and Archer enter the archive. Click for the full trailer.">
    </picture>
  </a>
</p>

<p align="center"><a href="https://github.com/JoY-423/sealed-archive-playtest/releases/download/v0.18.0/sealed-archive-m0.18-trailer-1080p60.mp4">The Thirteenth Page · 1080p / 60 fps · MP4</a><br><sub>Blender cinematics open and close the trailer. The middle 22 seconds show gameplay from the 2D pixel art build.</sub></p>

**You have three pieces of binding material left.** In the vault, a forbidden book offers to remember one move. Will you dodge into a counterattack to get your skill back sooner, or keep striking one enemy to detonate an ink seal? You can always close the book and save the material for your weapon.

## Offline solo and LAN co-op

| Choose a build | Direct download | After extracting |
| --- | --- | --- |
| Solo game, trailer, class guide and two fixed routes | [Solo bundle · 184.91 MB](https://github.com/JoY-423/sealed-archive-playtest/releases/download/v0.18.0/sealed-archive-m0.18-playtest.zip) | Open `开始试玩.html` |
| The same offline game without the trailer and guide | [Game only · 99.00 MB](https://github.com/JoY-423/sealed-archive-playtest/releases/download/v0.18.0/sealed-archive-m0.18-solo.zip) | Open `sealed-archive.html` |
| Play with friends on a local network | [LAN kit · 99.65 MB](https://github.com/JoY-423/sealed-archive-playtest/releases/download/v0.18.0/sealed-archive-m0.18-lan.zip) | Host runs `启动局域网.cmd` or `node server.cjs` |

**The game UI is in Simplified Chinese.** Extract the entire ZIP before opening the HTML in desktop Chrome or Edge. Solo play needs no installation. If you see code, right-click the HTML and choose your browser under **Open with**. Use one of the downloads above. GitHub’s automatic “Source code” archives contain the showcase files only.

[All release files](https://github.com/JoY-423/sealed-archive-playtest/releases/tag/v0.18.0)　·　[SHA-256 checksums](https://github.com/JoY-423/sealed-archive-playtest/releases/download/v0.18.0/SHA256SUMS.txt)　·　[Full-size poster](media/cover.jpg)

## Your first expedition

1. **Pick a class.** Try 裂刃骑士 (Knight) and hold **J** to keep swinging. With 星羽射手 (Archer), hold **J** to draw and release to fire. Full draw takes 0.95 seconds. Tick 初探 for an optional 35% reduction in incoming damage in solo play.
2. **Click 开启远征 to begin.** Walk through a lit doorway and follow the corridor. Step out of marked circles or lanes before attacking again. Press **Tab** for your map.
3. **Defeat the keeper.** Pick a weapon or skill upgrade after each boss. Clear all five floors to release the final seal.

| Pick one of ten explorers | Open the forbidden book |
| :---: | :---: |
| [![Class selection with the Knight highlighted](media/roster.png)](media/roster.png) | [![Three options at the vault desk](media/page.png)](media/page.png) |
| **A close-range strike in the sky gallery** | **Dodging a volley in the flooded archive** |
| [![A Knight swings in the sky gallery](media/knight.png)](media/knight.png) | [![The Pearl Tide Leviathan fires a fan of projectiles](media/pearl-tide.png)](media/pearl-tide.png) |

All gameplay screenshots here were captured in a browser running M0.18. Select an image to view it at full size.

<details>
<summary><b>Meet the other four keepers</b> · Boss screenshots and tactics with spoilers</summary>

| Ink-Vein Qilin | Prism Salamander |
| :---: | :---: |
| [![The Qilin guards the mountain gate](media/qilin.png)](media/qilin.png) | [![A salamander lurks among the crystals](media/prism.png)](media/prism.png) |
| When the shield returns, break the seal on the side platform. | Watch the burrow exit and move sideways to escape the crystal rain. |
| **Cinder Titan** | **Storm Crane** |
| [![The Titan vents after a charge](media/cinder.png)](media/cinder.png) | [![The Crane unleashes a ring of projectiles](media/storm-crane.png)](media/storm-crane.png) |
| Sidestep the charge, then attack during the two-second armor break. | Avoid the landing mark. Let the first ring spread before closing in. |

</details>

## Try a different page on the same route

Approach the book in the vault as the Knight or Archer and press **E**. Each player can borrow one page per floor for 3 pieces of binding material. The effect expires on the next floor. Closing the book costs nothing, and you can come back later.

| Option | What changes in combat |
| --- | --- |
| 追风批注 · Tailwind | Use Q, then dodge. If the first basic attack you start within 1.5 seconds deals damage, it takes up to 0.5 seconds off your remaining cooldown. |
| 重读批注 · Reread | Land three separate basic attacks on the same enemy. The third detonates an ink seal. Switching targets or missing for three seconds resets the count. |
| 合上禁书 · Close the book | Keep your material for the bindery or reinforcement. |

**Play a fixed route in your browser**

- [Seed 1 · The vault is on your path](https://joy-423.github.io/sealed-archive-playtest/#seed=1) — take the right exit to reach the book.
- [Seed 2 · A detour to the vault](https://joy-423.github.io/sealed-archive-playtest/#seed=2) — go left for the book, then return to the starting room and head right.

See [both route maps](https://joy-423.github.io/sealed-archive-playtest/page-routes.html) or open `禁页试玩入口.html` in the full solo bundle. Fixed runs do not save companion progress. [Start a shuffled run](https://joy-423.github.io/sealed-archive-playtest/) to keep it.

## Controls and co-op

| Action | Keyboard and mouse |
| --- | --- |
| Move / dodge | WASD or arrows / Shift |
| Auto-aim attack / manual attack | J / left click |
| Class skill | Q or right click |
| Interact / grapple in a corridor / build cover | E / F / B |
| Map / pause solo play | Tab or M / Esc |

**LAN co-op for 2–4 players.** Only the host needs Node.js 20 or newer. Start the LAN kit, open `http://127.0.0.1:4173/` and create a room. Friends on the same trusted network open the host’s displayed LAN address and enter the four-digit code. The encounter starts when all surviving players enter the room. Keep the terminal open and the server off the public internet.

## About this playtest

Desktop browsers are the primary target. LAN play has been checked with two browser sessions on one computer. Physical phones and separate devices still need testing.

[Report a problem](https://github.com/JoY-423/sealed-archive-playtest/issues) with your class, route or seed, room, browser and steps to reproduce it. Please hide personal information and network addresses in screenshots.

The downloads include the MIT license for the game code and the PixelFX license and credits. The project owner supplied four tracks created with Google Flow Music. Artwork, music and trailer rights are separate.

# Classic MineSweeper (PortMaster / LÖVE)
![Classic Mine Sweeper](banner.png)
A Minesweeper port for handhelds running **PortMaster**, built with **LÖVE 11.5**.
Teal background, cream tiles, orange flags, tilted numbers, particle effects, synthesized music, six color themes and a statistics screen.

Developed and tested on **Anbernic RG35XXH** with **muOS (Jacaranda)**.
The launcher also supports other custom firmwares (see [Compatibility](#compatibility)).

![Gameplay](01-theme-teal-klasik.png)

## Features

- 3 difficulty levels
  - Easy: 9x9, 10 mines
  - Medium: 16x16, 40 mines
  - Hard: 30x16, 99 mines
- First click is always safe
- Auto-reveal of empty areas and chording (open all neighbours of a satisfied number)
- Timer, mines counter and best time per level
- Shatter effect when opening tiles, chain explosions and screen shake on a mine, confetti on win
- Background music and all sound effects are generated in code (no audio files)
- 6 color themes: Teal Klasik, Tengah Malam, Senja, Hutan, Lavender, Kopi
- Statistics: games played, won, win rate, best time, average win time, win streak
- On-screen control hints
- Settings, best times and statistics are saved automatically

## Screenshots

![All themes and screens](collage.png)

## Controls

| Button | Action |
|---|---|
| D-Pad / Left stick | Move cursor |
| A | Open tile (on an opened number: chord) |
| B | Place / remove flag |
| X | Chord |
| Y | Restart current game |
| Start | Menu |
| Select + Start | Quit |

In the menu: **Up/Down** to choose, **A** to confirm, **B** to go back, **Left/Right** to change the theme.
There is also a **Swap A / B buttons** option in the menu if your layout is reversed.

## Installation

1. Install **PortMaster** on your device.
2. Make sure the **love_11.5** runtime is installed (PortMaster installs it together with other LÖVE ports).
3. Copy `Classic MineSweeper.sh` and the `classicminesweeper` folder into your ports folder, the same place where your other PortMaster games are.
4. Launch **Classic MineSweeper** from the Ports section.

The first launch shows a short "Loading music..." screen while the music is generated.

## Compatibility

Works with CFWs that support PortMaster (muOS, ArkOS, ROCKNIX/JELOS, AmberELEC, Knulli, TrimUI, ...).
The launcher detects both runtime styles automatically:

- a `love_11.5` **folder** (muOS)
- a `love_11.5.squashfs` **file** (most other CFWs)

The game is drawn at 640x480 and scaled to fit other screen sizes.
Only muOS on the RG35XXH has been tested by the author. If it does not work on your device, please open an issue and attach `classicminesweeper/log.txt`.

## Folder structure

```
Classic MineSweeper.sh
classicminesweeper/
├── game/
│   ├── main.lua
│   └── conf.lua
└── licenses/
    └── LICENSE.txt
logo/            (repo only, not needed on the device)
screenshots/     (repo only, not needed on the device)
LICENSE
README.md
```

## Save data

Settings, best times and statistics are written to `settings.txt` inside the game's LÖVE save folder (under `classicminesweeper/conf`).
Delete that file to reset everything, or use **Statistics > Y** in the game.

## Troubleshooting

- **Game closes right away:** open `classicminesweeper/log.txt`. It shows the CFW, the runtime folders it searched and the path it found.
- **Runtime not found:** install the `love_11.5` runtime through PortMaster. The launcher looks for a `love_11.5` folder (with `love.aarch64` inside) or a `love_11.5.squashfs` file under PortMaster's `libs` and `runtimes` folders.
- **No sound:** check the device volume and the **Music** option in the menu. If the music cannot be created, a "Music error" panel explains why and you can continue without music.
- **Wrong A/B behavior:** toggle **Swap A / B buttons** in the menu.
- **Cannot exit:** press **Select + Start**, or use **Menu > Quit**.

## Credits

- Port and code: **ktgkevin28-prog**
  - GitHub: [ktgkevin28-prog](https://github.com/ktgkevin28-prog)
  - Discord: Kepin 079
  - Reddit: kepin 7790
- Built with [LÖVE](https://love2d.org) and [PortMaster](https://portmaster.games)
- Visual style inspired by the "Classic Mine Sweeper" web game. This project is not affiliated with it and contains none of its assets.

## License

MIT License. See [LICENSE](LICENSE) for details.

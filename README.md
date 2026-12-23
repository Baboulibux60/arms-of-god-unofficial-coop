![Arms of God, unofficial co-op mod for two players](images/banner-en.jpg)

# Arms of God – 2-Player Co-op Mod (unofficial)

**English** · [Français](README.fr.md)

Play **Arms of God** with a friend, online or on the same PC. Free fan-made mod by **Baboulibux**.

### [⬇ Download the latest version](../../releases)

![Two ways to play: online or on the same PC](images/coop-en.jpg)

> **This is an early version.** It has mostly been tested with two copies of the game on one PC, so expect bugs. See [Known limits](#known-limits).

## What it does

- **Online co-op for 2**: each player has their own game and screen. You invite your friend through Steam.
- **Local co-op for 2**: one shared screen, with a camera that follows both Templars. Each player has their own shop, and their own health, souls and level on screen.
- **Your own build**: weapons, money and purchases are separate.
- **Death isn't the end**: a fallen player returns next wave. The crusade ends if both die.
- **Your rules**: enemy damage, health and numbers, wave length, shared or separate orbs and objectives.
- **Stay in touch online**: an arrow and a health bar for your ally, quick messages, a shared pause, and resources to give in the shop.
- **Play again**: start a new game with the same heroes, weapons and settings.
- **English and French**, following your game language.

![Pick your Templars together, set your own rules, see your ally's build, compare your results](images/features-en.jpg)

## Game modes

![The five modes](images/modes-en.jpg)

| Mode | What to expect |
|---|---|
| **Normal** | The game's own crusades, for two. |
| **Surprise** | A different rule drawn at random every wave. |
| **Purgatory** | The mod's own endless mode, for two or solo. Choose a safe or a cursed portal after each wave, and face a boss every 5 waves. |
| **Endless** | The game's tower, for two. |
| **Chaos** | The game's Chaos mode, for two. |

![Purgatory: portals, bosses, pacts and revives](images/purgatory-en.jpg)

In Purgatory, you can revive your ally. You also share an **ultimate** gauge that fills as you fight, faster with every kill, even when you are far apart. Once it is full, either player can set it off (B on a gamepad, R on a keyboard).

Vote for your ultimate on the hero screen. If you disagree, a draw decides:

| Ultimate | Effect |
|---|---|
| **Shockwave** | Sweeps away everything around you. |
| **Judgement** | Twelve pillars of fire fall on the strongest monsters. |
| **Sanctuary** | Heals and halves damage for 8 seconds. |
| **Time Stop** | Monsters almost stand still for 7 seconds. Bosses are only slowed. |
| **Resurrection** | Raises your ally, or heals, and throws monsters back. |
| **Holy Fury** | You both shoot and move faster for 10 seconds. |

![The six ultimates: Shockwave, Judgement, Sanctuary, Time Stop, Resurrection, Holy Fury](images/ultimates-en.gif)

## Ranks of power

The stronger your Templar gets, the more it shows. Your rank grows with your level, weapons, blessings and stats. It is purely visual and gives no bonus.

| Rank | Look |
|---|---|
| **Awakened** | A glow |
| **Blessed** | Flames |
| **Ardent** | Rings of energy |
| **Exalted** | Lightning |
| **Angel** | Small silver wings |
| **Archangel** | Large golden wings and a golden aura |
| **Seraph** | One great pair of wings, a halo and lightning |

A wave of light marks each new rank, and your ultimate takes its color. If you go down, your wings shatter until you are revived. The results screen shows each player's rank and your best rank, which is kept on your PC.

![The seven ranks of power: Awakened, Blessed, Ardent, Exalted, Angel, Archangel, Seraph](images/ranks-en.gif)

## Installation

You need Arms of God on Steam, on Windows. **Both players install the same version of the mod** (different versions do not work together), and must have the same version of the game.

1. Close the game.
2. Download the zip from the [releases page](../../releases) and extract it.
3. In Steam, right-click **Arms of God** → **Manage** → **Browse local files**.
4. Copy the `ArmsOfGod` folder from the zip into the window that opens, and agree to merge the folders. `dwmapi.dll` must end up next to `ArmsOfGod-Win64-Shipping.exe`.
5. Start the game from Steam as usual. A **COOP** button appears at the top right of the menu.

**To uninstall**, delete `dwmapi.dll` and the `ue4ss` folder in `ArmsOfGod\Binaries\Win64`.

## How to play

**Online:** the host clicks **COOP** → **HOST A GAME** → **INVITE A FRIEND**. The friend accepts the Steam invite, the host can change the mode with the **MODE** button, then both click **READY**.

**On one PC:** connect two gamepads, or one gamepad plus keyboard and mouse. Click **COOP** → **PLAY TOGETHER HERE**.

**Purgatory alone:** click **COOP** → **SOLO PURGATORY**.

The full guide is in `README.txt`, inside the zip.

## How it works

The mod plugs into the game with [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS), a modding tool for Unreal Engine games.

**Online**, each player runs the game on their own PC:

- **The host decides.** The match runs on their PC: monsters, damage taken, rewards and the end of each wave.
- **The guest does not wait.** Their moves and shots show at once on their screen, then the host confirms them.
- **Steam connects the two PCs.** It sends the invite and carries the messages, but decides nothing.

![Diagram of the netcode: the host decides, Steam carries the messages, the guest's game reacts at once and the host confirms](images/netcode-en.png)

**On one PC**, everything runs in the same game, with no network.

## Known limits

- Online play between two PCs had bugs in real games. They are fixed in our tests on one PC, but this is not yet confirmed between two PCs.
- Online, a short delay remains on your ally, orbs, the resource counter, health and revives.
- Local co-op has only been tested with simulated gamepads, including rumble and unplugging.
- In local co-op outside Purgatory, the chosen curse is only recorded on player 1.
- Once, in testing, the next wave did not start after the shop in an online game.
- The last two ranks of power have not been reached in a real run yet, so the strength they need is an estimate.
- A game update can break the mod.

## Good to know

- Your antivirus may flag `dwmapi.dll`. It loads the mod into the game and comes from [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS), an open-source mod loader.
- The mod sends no scores to the game's Steam leaderboards.
- The Supporter Pack armor colors stay reserved for its owners.
- The screenshots were staged to show each feature.

## Report a bug

Open an [issue](../../issues) and say what you were doing, which mode you were in, and whether you were the host or the guest. The file `ArmsOfGod\Binaries\Win64\ue4ss\UE4SS.log` helps a lot. Issues are public and the log can contain folder paths from your PC, so check it before posting.

## Credits

- Mod by **Baboulibux**.
- Mod loader: [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS), MIT license (included in the zip).
- **Arms of God** is made by Dark Jay Studio. This mod is not affiliated with or endorsed by the studio, and you need to own the game to use it.

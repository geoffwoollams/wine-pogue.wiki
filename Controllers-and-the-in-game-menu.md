# Controllers and the in-game menu

Xbox, PlayStation and Switch controllers work in every kind of game wine-pogue runs: Store and phone games, DOS and Windows 3.x games, file dialogs, and old games that only know the keyboard and mouse. The in-game menu is part of wine-pogue's Wine, so it works the same whether a game was started from Pogue, Lutris, Heroic, Steam or a terminal.

Using Pogue? Its own page covers the same menu and Pogue's controller settings: [Controllers and the in-game menu](https://github.com/geoffwoollams/pogue/wiki/Controllers-and-the-in-game-menu).

## Opening the menu

| Controller | Press together |
|---|---|
| Xbox, Steam Deck | **View** and **B** |
| PlayStation | **Create** and **○** |
| Switch | **−** and **A** |
| Keyboard | **Shift+Esc** |

With the mouse or touch: in full screen, rest the pointer at the very top of the screen and move it onto the small tab that shows (or swipe down from the top), and the title bar slides down. In a window the bar is where the window frame would be. Its menu button (three lines) opens the menu. Ordinary Windows programs have it too; games drawn by the graphics card keep your desktop's frame in a window, and programs that draw a title bar of their own keep theirs, so use the keys there. `WINE_OVERLAY_BAR=0` turns the bar off for ordinary Windows programs.

The game never gets that B. A controller that disconnects during a game also opens the menu, with the game paused.

In the menu, move with the D-pad or stick and choose with **A**. **B**, **Esc** or **Start** goes back to the game, and so does tapping the game beside the menu.

## What's in it

- **Resume**
- **Keyboard**: an on-screen keyboard for typing into the game with a controller (see below).
- **Pause Game**: **On** pauses the game behind the menu, **Off** leaves it running. It changes at once and is kept for the game's next start.
- **Save State** and **Load State**: in DOS games, four slots per game.
- **Volume**: the game's own volume, kept for its next start. Left and right change it 10% at a time, or choose **Louder**, **Quieter** and **Mute**.
- **Screenshot**: a PNG of the game without the menu, in `~/Pictures/Screenshots` (your desktop's pictures folder).
- **Achievements**: in games signed in to Xbox Live, with your gamertag and picture at the top.
- **Quit Game**, which asks first. For games with no way out of their own.

The menu's stripes drift slowly and come to rest after five minutes with nothing pressed; `WINE_OVERLAY_MOTION=0` keeps them still.

The time is shown at the top, and the battery on a laptop or Steam Deck.

While the menu is open, the game waits behind it: DOS games pause in DOSBox-X, Store and phone apps are suspended as Windows does (so they save first), and other games are frozen. Minecraft keeps running (`WINE_OVERLAY_PAUSE=0` is its default), so LAN and online worlds don't stop.

When a game unlocks an Xbox Live achievement, a notice shows at the top of the screen for a few seconds without pausing it. For now it shows only the achievement's number: the names and pictures are on Xbox Live's servers. Everything a game reports is kept in the prefix's `AppData\Local\wine-pogue\Achievements`, so they can be filled in later.

### The keyboard

| Controller | Does |
|---|---|
| D-pad or stick | Move between keys |
| **A** | Type the key |
| **X** | Delete |
| **Y** | Space |
| **Start** | Done |

In a game the menu pauses, your text is typed into the game when the menu closes. In a game that keeps running behind it (Minecraft), it's typed key by key as you go, so a chat line appears in the game as you write it.

### Menu options

The menu's settings come from the game's environment, so each game can have its own. All of them are in [Options](Options#in-game-menu); the ones launchers use most:

```bash
WINE_OVERLAY_TITLE="My Game"            # the game's name in the menu
WINE_OVERLAY_ICON=~/Pictures/game.png   # its icon beside the name
WINE_OVERLAY_LOGO=~/Pictures/logo.png   # a launcher's logo instead of wine-pogue's name
WINE_OVERLAY_COLOR=#4aa3ff              # its lines and highlights
WINE_OVERLAY_PAUSE=0                    # leave the game running behind the menu
WINE_OVERLAY=0                          # no menu for this game
```

## DOS and Windows 3.x games

Games from before controllers were common know only the keyboard (and in Windows 3.x, the mouse), so a controller types their keys. By default:

| Controller | DOS game | Windows 3.x program |
|---|---|---|
| D-pad and left stick | Arrow keys | Arrow keys |
| A | Enter | Enter |
| B | Alt | Alt |
| X | Space | Space |
| Y | Ctrl | Ctrl |
| Start | Esc | Esc |
| View | Tab | Tab |
| LB / RB | Shift / F1 | Shift / F1 |
| LT / RT | Page Up / Page Down | Right click / left click |
| Right stick | | Moves the mouse |
| Left / right stick click | Y / N | Y / N |

- **Questions at the start.** Hold **View** and press the D-pad's up, right, down or left for **1**, **2**, **3** or **4**. View's own key (Tab) comes when View is let go by itself, so View can be held for these and for the menu. `WINE_VIEW_KEYS=0` turns this off in Windows 3.x programs (`POGUE_VIEW_KEYS=0` in DOS games).
- **Joystick games.** A DOS game that reads a joystick gets the controller as its joystick, and the buttons it uses stop typing their keys, so a press isn't taken twice.
- **The mouse in Windows 3.x.** The right stick moves a cursor of its own. `WINE_PAD_CURSOR=0` doesn't draw it; `=window` draws it in a window of its own.

### Button layouts (WINE_PAD_MAP)

`WINE_PAD_MAP` gives a game its own layout: `input=action` pairs separated by spaces. Anything you don't name keeps its default.

```bash
WINE_PAD_MAP="a=space rstick=wasd lt=none" wine GAME.EXE
```

**Inputs:** `a b x y start back lb rb lt rt ls rs up down left right`, and the sticks `lstick` and `rstick`. PlayStation names work too: `cross circle square triangle options share l1 r1 l2 r2 l3 r3`.

**A button** takes:

- a key: `a`-`z`, `0`-`9`, `f1`-`f12`, `enter esc space tab backspace alt ctrl shift up down left right pgup pgdn home end ins del`, a side of its own with `lshift rshift lctrl rctrl lalt ralt` (`alt ctrl shift` are the left ones), `kp0`-`kp9`, `kpplus kpminus kpstar kpslash kpperiod numlock scrolllock` ...;
- `lmouse`, `rmouse` or `mmouse` (not in DOS games);
- `none`;
- or up to four of them joined by `+`, pressed together while the button is held. Ctrl, Alt and Shift go down first and up last.

**A stick** takes `arrows`, `wasd`, `mouse` (not in DOS games) or `none`.

Examples:

```bash
# Ctrl+Alt on A, for a DOS game that wants both
WINE_PAD_MAP="a=ctrl+alt" wine GAME.EXE

# A is Enter in the menus and Alt in play
WINE_PAD_MAP="a=enter+alt" wine GAME.EXE

# move with W A S D on the left stick, fire with the right trigger
WINE_PAD_MAP="lstick=wasd rt=space" wine GAME.EXE
```

### Old Windows programs (WINE_PAD_INPUT)

`WINE_PAD_INPUT=1` makes a controller the keyboard and mouse in a 32-bit or 64-bit Windows program that knows only those (Windows XP's Solitaire, Minesweeper, 3D Pinball ...), with the same layout as Windows 3.x programs and `WINE_PAD_MAP` for its own. Leave it unset for games that read the controller themselves, or each press is taken twice.

## Phone games and tilting

In phone games the mouse wheel and a controller's triggers pinch, as two fingers would. A controller's gyro (DualSense, DualShock 4, Switch Pro and Joy-Con) becomes the motion sensor of games that steer by tilting; without one, the left stick and the arrow keys tilt the phone.

| Variable | Effect |
|---|---|
| `WINE_UWP_IMU_AXES="-y,x,z"` | Which of the controller's motion axes is which of the game's (a minus flips one) |
| `WINE_WHEEL_PINCH=0` | No pinching with the wheel and triggers; `1` gives it to any app |
| `WINE_UWP_TILT=0` | No tilting with the stick and arrow keys; `1` gives it to any app |

## Steam Input

- **Steam's desktop layouts.** On a desktop with Steam running (the Steam Deck's Desktop Mode, or a PC with Steam Input on), Steam types keys and moves the mouse for the controller: arrows for the D-pad, Enter for A, Escape for B, and so on. Without help, games would get each press twice: once from the controller and once from Steam's key. wine-pogue drops Steam's keys and mouse input while Steam's virtual controller is there and the input comes with a controller press, in games, in DOS and Windows 3.x games and in the in-game menu. A keyboard and mouse of your own work as usual.
- **Steam Deck.** DOS games use the Deck's own controller layout, so the D-pad, bumpers, View and Menu press the right keys. In Steam's Gaming Mode the in-game menu opens over the game as Steam's own does. See [Steam Deck](Steam-Deck).

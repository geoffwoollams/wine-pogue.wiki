# DOS and Windows 3.x

wine-pogue runs DOS games and Windows 3.x programs the way you start any Windows program: `wine GAME.EXE`. Wine's **winevdm** sees which kind of program it is, runs Windows 3.x programs with Wine's 16-bit support, and hands DOS games to wine-pogue's own **DOSBox-X**.

Both need a runner with 32-bit support: the standard one or the one with Gecko, not `-64only`.

In [Pogue](https://github.com/geoffwoollams/pogue) all of this has menus: see Pogue's [DOS games](https://github.com/geoffwoollams/pogue/wiki/DOS-games) and [Old Windows](https://github.com/geoffwoollams/pogue/wiki/Old-Windows) pages. Whole Windows 3.x to ME installs booted in DOSBox-X are a Pogue feature, so they're covered there.

## DOS games

```bash
cd ~/Games/Keen
WINEPREFIX=~/Games/prefixes/retro ~/path/to/wine-<version>/bin/wine KEEN1.EXE
```

The first time, winevdm asks `win16rt` to download wine-pogue's DOSBox-X build. It's checked against its SHA-256 and unpacked once for your user, into `~/.local/share/wine-pogue/dosbox-x`, not into each prefix. Then the game goes straight in, full screen with wine-pogue's title bar, with:

- a 4:3 picture with a CRT look (the `crt-lottes-flat` shader);
- a Sound Blaster 16 (with accurate OPL3 FM music) and General MIDI music on an MPU-401, played by FluidSynth with the GeneralUser GS SoundFont;
- an S3 SVGA card, which runs CGA, EGA, VGA and VESA games alike;
- a speed suited to the game's year;
- frames shown in step with the display.

To use a DOSBox already on your system instead: `WINEDOSBOX=dosbox-x`, `dosbox-staging` or `dosbox`.

### The picture

`WINEDOSBOX_SHADER` picks any of the shaders DOSBox-X ships. A few:

| Shader | Look |
|---|---|
| `crt-lottes-flat` | Scanlines, shadow mask and glow on a flat screen (the default) |
| `none` | Sharp pixels, no CRT effects |
| `crt-geom` | A curved CRT screen |
| `crt-lottes` | The default's original, curved |
| `crt-easymode` | A lighter CRT look |
| `crt-aperture` | A Trinitron-like monitor's vertical stripes |
| `crt-hyllian` | Sharp CRT scanlines |
| `zfast_crt` | A quick CRT look for slower graphics chips |
| `tv2x` | A TV's softer picture |
| `pixel_perfect` | Sharp pixels in whole-number sizes, with borders |
| `pixel_perfect-scanlines` | The same with dark lines between rows |
| `sharp` | Sharp pixels, edges smoothed when the size isn't a whole number |
| `xbr-lv2`, `advmame2x` | Pixel art smoothed |

```bash
WINEDOSBOX_SHADER=none wine KEEN1.EXE
```

`WINEDOSBOX_WINDOWED=1` starts in a window, and `WINE_WIN16_FRAME=system` gives the game DOSBox's own window, with its menus, instead of wine-pogue's title bar. `WINEDOSBOX_VSYNC=0` shows frames as soon as they're drawn.

### Speed

By default the emulated PC suits the year on the game's program file:

| Program's date | Like | DOSBox cycles |
|---|---|---|
| up to 1985 | IBM PC and XT, 4.77 MHz 8088 | `fixed 300` |
| 1986 to 1988 | AT, 286 at 8 to 12 MHz | `auto 1500 limit 80000` |
| 1989 to 1991 | 386SX and 386DX at 16 to 33 MHz | `auto 4000 limit 80000` |
| 1992 and 1993 | 386DX-40, 486SX-25 | `auto 9000 limit 80000` |
| 1994 on | 486DX2-66 and later | `auto 20000 limit 80000` |

A date that makes no sense (before 1981 or after 2002) gets `auto 3000 limit 80000`. Set your own with `WINEDOSBOX_CYCLES`, which takes any DOSBox cycles setting:

```bash
WINEDOSBOX_CYCLES="fixed 8000" wine TYRIAN.EXE
WINEDOSBOX_CYCLES=max wine QUAKE.EXE
```

While playing, **Ctrl+F11** slows the game down and **Ctrl+F12** speeds it up.

### CD games

```bash
WINE_CD_IMAGE=~/Games/MyGame/disc.cue wine GAME.EXE
```

The game finds the image as drive D: (`WINEDOSBOX_CD_DRIVE=E` for another letter), with its CD music. It takes a `.cue` with its `.bin` or `.wav` tracks, or an `.iso`; for a game on several discs, list them separated by `;`. **Ctrl+F4** changes disc.

### Network play (IPX)

For DOS games with IPX multiplayer (Doom, Warcraft II, Duke Nukem 3D and the like), through DOSBox-X's IPX tunnel over UDP port 213:

```bash
# the host
WINEDOSBOX_IPX=server wine DOOM2.EXE
# everyone else: the host's name or address, with :port if it isn't 213
WINEDOSBOX_IPX=192.168.1.20 wine DOOM2.EXE
```

Then choose the game's IPX network game on every computer. It works over the internet too, if the host's UDP port 213 can be reached.

### Save states

The [in-game menu](Controllers-and-the-in-game-menu) (View and B, or Shift+Esc) has **Save State** and **Load State** in DOS games, with four slots per game. The game pauses in DOSBox-X while the menu is open.

## Windows 3.x programs

```bash
WINEPREFIX=~/Games/prefixes/retro ~/path/to/wine-<version>/bin/wine SKI.EXE
```

wine-pogue shows them scaled up sharp, menus and dialogs too, on the 256-colour palette display they were written for, with wine-pogue's title bar. It also fixes bugs in Wine's 16-bit support that broke games (DOS calls from Windows 3.x DLLs, dialogs left unpainted, OLE servers that couldn't close).

| Variable | Effect |
|---|---|
| `WINE_WIN16_FULLSCREEN=1` | Start main windows full screen |
| `WINE_WIN16_ZOOM=2` | How much a resizable main window is scaled up in full screen (0.25 to 5) |
| `WINE_WIN16_FRAME=system` | Your desktop's window frame instead of wine-pogue's title bar |
| `WINE_256COLORS=0` | A true-colour display instead of the 256-colour one |
| `WINE_CD_IMAGE=...` | The game's CD image: its CD music plays through MCI `cdaudio` |

### MIDI music

Windows 3.x and Windows 9x games that play MIDI are heard through a built-in synthesizer (Wine's FluidSynth), the first MIDI output, as Windows' own software synth is. It uses the SoundFont that comes with wine-pogue's DOSBox-X (GeneralUser GS, in `~/.local/share/wine-pogue/dosbox-x/soundfonts`), or one installed on your system. Choose another with `WINE_MIDI_SOUNDFONT=/path/to/font.sf2`; `WINE_MIDI_SOUNDFONT=none` turns the synthesizer off, so MIDI goes to the ALSA MIDI ports.

### Runtimes: win16rt

Programs made with Visual Basic 1 to 3 need its runtime (`VBRUN100.DLL`, `VBRUN200.DLL`, `VBRUN300.DLL`), and the Microsoft Entertainment Pack games share helper libraries (`WEPUTIL.DLL`, `WEP4UTIL.DLL`, `FIELD100.DLL` and `THREED.VBX`). Windows had them from whatever installed them; Wine has none. wine-pogue's `win16rt` downloads the archives they were published in, checks each archive and file against its SHA-256, and copies the files into the prefix's `C:\windows\system`.

It runs by itself: in the background when a prefix is made, and when a program asks for a runtime it can't find. You can also run it yourself (it is a 32-bit program, in the prefix's `syswow64`):

```bash
export WINEPREFIX=~/Games/prefixes/retro
WINE=~/path/to/wine-<version>/bin/wine

$WINE 'C:\windows\syswow64\win16rt.exe' vbrun300.dll   # just these
$WINE 'C:\windows\syswow64\win16rt.exe' --all          # every runtime, plus DOSBox-X, plus the drivers below
$WINE 'C:\windows\syswow64\win16rt.exe' --dosbox       # only wine-pogue's DOSBox-X
$WINE 'C:\windows\syswow64\win16rt.exe' --drivers      # only the drivers
```

- `--all` installs every runtime and wine-pogue's DOSBox-X, and downloads the drivers, saying what it does as it goes: handy for setting up a prefix ahead of time.
- `--drivers` downloads the drivers Pogue puts into a whole Windows 3.1 it boots in DOSBox-X (S3's display driver and Creative's Sound Blaster 16 driver) into the download cache, where Pogue takes them from.

The downloaded archives are kept in Wine's download cache, `~/.cache/wine/win16`, so other prefixes don't download them again. Where each file comes from is built in, and wine-pogue's `downloads.txt` can add other sources; see [Offline machines](Offline-machines). `WINE_NO_RUNTIME_DOWNLOADS=1` uses only what's already downloaded.

## Controllers

A controller types the keys these games know. Holding **View** and pressing the D-pad types 1 to 4, for the "press 1 for VGA" questions many games start with, and a DOS game that reads a joystick gets the controller as its joystick. Layouts per game with `WINE_PAD_MAP`: see [Controllers and the in-game menu](Controllers-and-the-in-game-menu#dos-and-windows-3x-games).

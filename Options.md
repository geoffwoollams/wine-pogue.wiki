# Options

wine-pogue's options are environment variables. Set them:

- **in Pogue**: in a game's options (its box for your own environment variables, `NAME=value`, one per line);
- **in Lutris, Heroic or Bottles**: in the game's environment variables (see [Other launchers](Other-launchers));
- **in a terminal or script**: before the command, `WINE_CORE_WINDOWED=1 wine Game.exe`, or with `export`.

A variable you set wins over the defaults the runner carries for known apps (its copy of [`apps/`](https://github.com/geoffwoollams/wine-pogue/tree/main/apps)). Unset means the default described.

## Window and screen

| Variable | Effect |
|---|---|
| `WINE_CORE_WINDOWED=1` | Run in a window (the app's launch size, else maximised) with wine-pogue's title bar instead of full screen; `=system` uses your desktop's window frame instead |
| `WINE_CORE_FULLSCREEN=0` | Start the way the app last asked (in a window, if it asked for one), and phone apps in their phone-sized window. Unset (or `1`): full screen, also from Lutris, Heroic or the command line; `WINE_CORE_WINDOWED` still wins |
| `WINE_UWP_NO_SPLASH=1` | Don't show the app's splash screen while it loads |
| `WINE_CORE_SCALE=1.5` | Report a display scale (like Windows' 150% setting); leave unset for 100% |
| `WINE_POINTER=shown` | Always show the mouse pointer over the program's windows; `=hidden` never shows it. Unset (or `idle`): hidden until the mouse moves or clicks, and again after it rests 3 seconds |
| `WINE_CURSOR_SCALE=2` | Draw a program's own mouse cursors this many times bigger (0.25 to 8; `1.5` works too), for games whose cursors are tiny on a large screen |
| `WINE_UWP_PHONE=1` | Run the app as on a Windows 10 Mobile phone; `0` never. By default it's on for a package made for phones only and for Windows Phone 8.1 apps |

## Older Windows games

| Variable | Effect |
|---|---|
| `WINE_WINVER=win95` | The Windows version the programs of this start are told they run on (`win95`, `win98`, `winme`, `nt40`, `win2k`, `winxp`, `win7`, `win10`, ...), for games that refuse another (Myst wants Windows 95). Unset: the prefix's version |
| `WINE_256COLORS=1` | Give any program the 256-colour palette display (256-colour Windows 95 games). `=0` shows Windows 3.x programs on a true-colour display instead |
| `WINE_EMULATE_MODESET=1` | Give the program the screen modes it asks for (640x480 in 256 colours) and scale its picture to the screen instead of changing the screen's mode; `=2` accepts the mode without changing anything and tells the program the screen is that size (for `WINE_SCALE_GAME`); `=0` changes the real mode. Unset: the prefix's setting |
| `WINE_SCALE_GAME=1` | Show a 32-bit game's main window full screen and scaled up as a whole, in proportion, with wine-pogue's title bar |
| `WINE_DDRAW_MAXGAMETICKS=60` | At most this many DirectDraw flips a second (1 to 1000), for old games that run one game tick per flip and play too fast on a high refresh rate display |
| `WINE_MIDI_SOUNDFONT=/path/to/font.sf2` | The SoundFont MIDI music is played with (a Linux or Windows path); `none` turns the built-in synthesizer off, so MIDI goes to the ALSA MIDI ports |
| `WINE_CD_IMAGE=/path/game.cue` | A game's CD as an image (`.cue` with its `.bin` or `.wav` tracks, or `.iso`; several separated by `;`, one per disc). Windows 3.x and Windows programs play its CD music through MCI `cdaudio`; for DOS games see below |

A Windows 95-era 640x480 game usually wants all three:

```bash
WINE_EMULATE_MODESET=2 WINE_256COLORS=1 WINE_SCALE_GAME=1 wine GAME.EXE
```

## Windows 3.x programs

| Variable | Effect |
|---|---|
| `WINE_WIN16_FULLSCREEN=1` | Start Windows 3.x programs' main windows full screen |
| `WINE_WIN16_ZOOM=2` | How much a resizable Windows 3.x main window is scaled up in full screen (0.25 to 5; 1 when unset) |
| `WINE_WIN16_FRAME=system` | Give Windows 3.x programs your desktop's window frame instead of wine-pogue's title bar, and DOS games DOSBox's own window |
| `WINE_PAD_CURSOR=0` | Don't draw the cursor the controller's right stick moves in Windows 3.x programs; `=window` draws it in a window of its own instead |

## DOS games

| Variable | Effect |
|---|---|
| `WINEDOSBOX=dosbox-staging` | Run DOS games in a DOSBox installed on the system (`dosbox-x`, `dosbox-staging` or `dosbox`) instead of wine-pogue's own DOSBox-X |
| `WINEDOSBOX_WINDOWED=1` | Start DOS games in a window instead of full screen |
| `WINEDOSBOX_SHADER=name` | The picture's shader: `none` for sharp pixels, or another of DOSBox-X's shaders, such as `crt-geom` for a curved screen (default `crt-lottes-flat`) |
| `WINEDOSBOX_CYCLES=...` | The emulated PC's speed (e.g. `fixed 8000`); by default it suits the game's year |
| `WINEDOSBOX_IPX=server` | IPX network play through DOSBox-X's IPX tunnel: one player's game uses `server`, the others that computer's address (UDP port 213) |
| `WINEDOSBOX_CONF=dos.ems=false;cpu.core=normal` | Extra DOSBox-X settings for one game, each `<section>.<setting>=<value>`, separated by `;`; they come after wine-pogue's own. The known games list uses it for games with a quirk (Ultima VII wants no EMS). |
| `WINEDOSBOX_PRE=mount d .. -t cdrom\|c:` | DOS commands (separated by `\|`) run in the game's folder just before it starts: a CD folder to mount, a drive to switch to. |
| `WINEDOSBOX_VSYNC=0` | Show frames as soon as DOSBox draws them instead of in step with the display (which can tear) |
| `WINE_CD_IMAGE=/path/game.cue` | The game's CD image (as above): DOS games find it as drive D:, with its CD music; Ctrl+F4 changes disc |
| `WINEDOSBOX_CD_DRIVE=E` | The drive letter `WINE_CD_IMAGE` gets in DOS games, instead of D |

More in [DOS and Windows 3.x](DOS-and-Windows-3x).

## In-game menu

| Variable | Effect |
|---|---|
| `WINE_OVERLAY=0` | No in-game menu (View and B, Shift+Esc) for this game |
| `WINE_OVERLAY_BAR=0` | No title bar of wine-pogue's on ordinary Windows programs; `=window` keeps it only on windows, `=fullscreen` only the one that slides down over full screen games |
| `WINE_OVERLAY_MOTION=0` | The menu's stripes stay still (Pogue's **Reduce motion**) |
| `WINE_OVERLAY_PAUSE=0` | The menu leaves the game running behind it instead of freezing it, and the game isn't told it lost the focus, so it doesn't pause itself either (Minecraft's default, for LAN and online worlds). The menu's **Pause Game** changes it for the game |
| `WINE_OVERLAY_SUSPEND=0` | Store and phone apps are frozen at once by the menu, without being suspended first |
| `WINE_OVERLAY_DISCONNECT=0` | A controller that disconnects doesn't open the menu |
| `WINE_OVERLAY_ACHIEVEMENTS=0` | No popup when the game unlocks an Xbox Live achievement |
| `WINE_OVERLAY_LOGO=/path/logo.png` | A launcher's own logo above the menu instead of wine-pogue's name (PNG, JPEG, BMP ...; scaled to fit) |
| `WINE_OVERLAY_TITLE="Game"` | The game's name in the menu (default: its window's title) |
| `WINE_OVERLAY_ICON=/path/icon.png` | The game's icon beside its name in the menu |
| `WINE_OVERLAY_COLOR=#4aa3ff` | The menu's colour (its diagonal lines, highlighted item and tagline; default this blue) |

For a launcher's own look:

```bash
WINE_OVERLAY_LOGO=~/.local/share/mylauncher/logo.png WINE_OVERLAY_COLOR=#e0457b \
WINE_OVERLAY_TITLE="My Game" WINE_OVERLAY_ICON=~/Pictures/my-game.png wine Game.exe
```

## Controllers

| Variable | Effect |
|---|---|
| `WINE_PAD_MAP="a=space rstick=wasd lt=none"` | A DOS, Windows 3.x or `WINE_PAD_INPUT` game's own controller layout. See [Controllers and the in-game menu](Controllers-and-the-in-game-menu#button-layouts-wine_pad_map) |
| `WINE_PAD_INPUT=1` | A controller acts as the keyboard and mouse in a 32-bit or 64-bit Windows program that knows only those (Windows XP's Solitaire, Minesweeper, 3D Pinball ...), with the same layout as Windows 3.x programs. Leave it unset for games that read the controller themselves, or a press is taken twice |
| `WINE_VIEW_KEYS=0` | View and the D-pad don't type 1 to 4 in Windows 3.x programs, and View's key comes as it is pressed (`POGUE_VIEW_KEYS=0` in DOS games) |
| `WINE_QUIT_HOLD=0` | A controller's B pressed while View is held reaches the game too (it is kept for the in-game menu) |
| `WINE_WHEEL_PINCH=0` | No pinching with the mouse wheel and a controller's triggers in phone mode; `1` gives it to any app |
| `WINE_UWP_TILT=0` | No virtual tilt in phone mode (the left stick and arrow keys tilting the phone when no controller has a motion sensor); `1` gives it to any app |
| `WINE_UWP_IMU_AXES="x,y,z"` | Which of a controller's motion axes is which of the game's (`"-y,x,z"`: a minus flips one), for games that steer by tilting |
| `WINE_UWP_IMU_FAKE=1` | A synthetic motion sensor, for testing tilt games without a controller that has one |

## Network and Xbox Live

| Variable | Effect |
|---|---|
| `WINE_UWP_GAMERTAG=name` | The player name apps see for the offline Xbox user, and Minecraft's LAN name (default: the first name from your account's full name, or else your Linux user name with a capital first letter) |
| `WINE_UWP_GAMERPIC=file` | The offline Xbox player's gamer picture: a PNG or JPEG (a Linux or Windows path). Default: none (a transparent picture) |
| `WINE_UWP_XBL_PRIVILEGES=...` | The offline Xbox account's privileges, space-separated numbers (default: an adult account's; empty for none) |
| `WINE_UWP_XBL_DENY=...` | Privileges taken away from the offline Xbox account, whatever its list: parental controls, e.g. `254` multiplayer sessions, `252` communications, `247` user-created content |
| `WINE_UWP_XBL_FAKE=0` | Turn off the offline Xbox Live, which answers an app's Xbox Live requests on your PC as for a signed-in player. Off by itself with `WINE_UWP_OFFLINE` or `WINE_UWP_BLOCK_NET` |
| `WINE_UWP_XBL_LOG=1` | List each request the offline Xbox Live answers, and with what, in the log |
| `WINE_UWP_OFFLINE=1` | Report no internet connection to the app, as Windows does offline. For apps that otherwise keep retrying their online services |
| `WINE_UWP_BLOCK_NET=1` | No network beyond this computer: names other than `localhost` don't resolve, and connecting to anything but loopback fails as with the cable out. Set it empty or `0` to switch it off for a game whose defaults turn it on |
| `WINE_UWP_NET_FAIL_MS=2000` | With `WINE_UWP_BLOCK_NET`, how long the first lookup of each refused name takes to fail (0 for none) |
| `WINE_UWP_BLOCK_ADS=1` | No ads: ad networks' server names don't resolve, so an app's ads don't load and the rest of its network works. A list instead of `1` (`name;name`, a name matching its subdomains) blocks those names too |
| `WINE_UWP_LAN_FRIENDS=0` | Don't announce yourself to, or list, the other wine-pogue players on your network. While Minecraft is open, your gamertag and offline user ID are otherwise broadcast on the local network (UDP 47584) |
| `WINE_UWP_BLOCK_TELEMETRY=0` | Let apps reach the two telemetry servers Minecraft reports to, which are blocked in every app otherwise |
| `WINE_REPORT_HOSTNAMES=1` | Report the PC's real IP addresses to the app (off by default) |

### Ports

wine-pogue players on the same network find each other by themselves. If a computer has a firewall, it has to let these in:

| For | Ports | To turn it off |
|---|---|---|
| Games made for Steam: friends, lobbies and multiplayer | UDP 47624 for finding players, and a TCP port that is a different one each time | `WINE_UWP_STEAM_LAN=0` |
| Old games that used GameSpy: the list of servers | UDP 47592 for finding servers, and the port the game itself plays on | `WINE_UWP_GAMESPY_FAKE=0` |
| [DOS games over IPX](DOS-and-Windows-3x#network-play-ipx) | UDP 213, only on the computer that hosts | don't set `WINEDOSBOX_IPX` |

As the TCP port of Steam games can't be named, let in everything from the other player's computer instead: `sudo ufw allow from 192.168.1.20` with ufw, for example. Do this only for a computer you trust.

Two players on one LAN, each with their own name:

```bash
WINE_UWP_GAMERTAG=Alex wine Minecraft.Windows.exe
```

A game kept off the network entirely:

```bash
WINE_UWP_BLOCK_NET=1 wine Game.exe
```

## Store apps

| Variable | Effect |
|---|---|
| `WINE_UWP_LOCATION=lat,lon[,accuracy[,source]]` | The player's location, which apps get from `Geolocator` (Weather, maps, local news): degrees, the accuracy in metres (100 unless given) and where it came from (`wifi`, `ip`, `satellite`, `cellular` or `manual`). Unset: apps are told location is turned off |
| `WINE_UWP_MC_SKIN=file.png`, `WINE_UWP_MC_SKIN_MODEL=classic\|slim` | Your own Minecraft skin (a 64x64, 64x32 or 128x128 PNG), worn in the game and seen by LAN players. Pogue sets it from your profile. Phones and consoles show it only with **Only show trusted skins** off |
| `WINE_MESSAGEDIALOG_AUTO=Continue` | Answer an app's pop-up dialogs without showing them: the first button whose label starts with this text (or a button number). `WINE_MESSAGEDIALOG_AUTO=` (empty) shows them again for a game whose defaults set it |
| `WINE_UWP_PICKER_AUTO=cancel` | Answer file and folder pickers without a dialog: `cancel`, or the Windows path of the file or folder to pick |
| `WINE_UWP_NO_MICROPHONE=1` | The app sees a computer without a microphone |
| `WINE_POGUE_H264_ENCODER=nvenc` | The video encoder apps record with: `nvenc` (NVIDIA), `vaapi` (AMD, Intel) or `openh264`. By default the first of these that works |
| `WINE_APP_STORE_ID=...` | The Store ID reported for the app (it isn't in the package manifest), for apps that need it |
| `WINE_APP_STORE_PACKAGES=...` | Free add-ons reported as owned: `StoreId:InAppOfferToken:Kind` entries separated by `;`, Kind `Durable` (default) or `Consumable` |

A weather app set to London, a place chosen by hand, accurate to 1 km:

```bash
WINE_UWP_LOCATION=51.5072,-0.1276,1000,manual wine App.exe
```

## Old games' online services

See [Playing old games together](Playing-old-games-together).

| Variable | Effect |
|---|---|
| `WINE_UWP_STEAM_FAKE=0` | Turn off the offline Steam (Pogue's **Use the real Steam**), for a game run through a real Steam client |
| `WINE_UWP_STEAM_LAN=0` | Steam games don't look for other players on your network |
| `WINE_UWP_STEAM_INVITES=1` | Accept Steam game invitations without asking. |
| `WINE_UWP_STEAM_LANGUAGE=name` | The language Steam games see (e.g. `german`, `schinese`; default: your system's language). |
| `WINE_UWP_STEAM_DIR=folder` | Where the offline Steam keeps cloud saves, stats and achievements (default `~/.local/share/wine-pogue/steam`) |
| `WINE_UWP_GOG_FAKE=0` | Games use their own GOG Galaxy files, which need the real Galaxy client |
| `WINE_UWP_GOG_LAN=0` | Don't look for other wine-pogue players on the network for GOG games (no shared lobbies or peer-to-peer packets). |
| `WINE_UWP_GOG_DIR=folder` | Where the offline GOG Galaxy keeps a game's stats, achievements and files (default `~/.local/share/wine-pogue/gog`). |
| `WINE_UWP_GFWL_FAKE=0` | The offline Games for Windows Live signs nobody in |
| `WINE_UWP_GFWL_DIR=folder` | Where it keeps profile settings and achievements (default `~/.local/share/wine-pogue/gfwl`) |
| `WINE_UWP_GFWL_PORT=47640` | The UDP port its games are found on |
| `WINE_UWP_GAMESPY_FAKE=0` | Turn off the stand-in for GameSpy |
| `WINE_UWP_DISCORD_FAKE=0` | Turn off the offline Discord: games that look for Discord's local pipe find none, as in plain Wine. Otherwise it answers them (as the player named by `WINE_UWP_GAMERTAG`). |

## Web views

| Variable | Effect |
|---|---|
| `WINE_UWP_WEB_BLOCK=name;name` | More web addresses web views refuse (a name matches its subdomains), added to the built-in telemetry list; `0` refuses nothing |
| `WINE_UWP_WEB_USER_AGENT=...` | The user agent web views send and report (default: Windows' WebView's) |
| `WINE_UWP_WEBVIEW2=package` | Leave WebView2 to the app's own library |
| `WINE_UWP_ELECTRON=/path/to/folder` | Use another Electron (see [Web pages in apps](Web-pages-in-apps#options)) |
| `WINE_UWP_ADS=local` | Answer the Unity ad SDK of Microsoft's casual games in the process: a rewarded video counts as watched at once and banners stay empty |

Web pages in apps (WebView, WebView2, Windows Phone's WebBrowser and Internet Explorer's control) are shown by Electron, which is in the runner. For their console output and script errors in the log, use `WINEDEBUG=+webengine` (see [Reporting problems](Reporting-problems)). More in [Web pages in apps](Web-pages-in-apps).

## Downloads

| Variable | Effect |
|---|---|
| `WINE_NO_RUNTIME_DOWNLOADS=1` | Don't download the Windows 3.x runtimes (Visual Basic, Entertainment Packs), S3's and Creative's Windows 3.1 drivers, DOSBox-X or a newer Electron; use only what is already downloaded. `downloads.txt` isn't fetched either |
| `WINE_POGUE_DOWNLOADS_URL=https://...` | Fetch `downloads.txt` from this address instead of pogue-data's |
| `WINE_UWP_ADDON_DOWNLOAD=1` | Offer to download Wine Mono when it's missing, as plain Wine does |

See [Offline machines](Offline-machines).

## Prefix, logs and starting

| Variable | Effect |
|---|---|
| `WINEBOOT_HIDE_DIALOG=1` | Make or update a prefix without the window Wine shows meanwhile |
| `WINEDEBUG=-all` | Turn off logging. A release logs errors only; `WINEDEBUG=err+all,fixme+all,+twinapi` gives the full log (see [Reporting problems](Reporting-problems)) |
| `UWP_WRAPPER="mangohud gamemoderun"` | In Pogue only: a command to start the game's Wine through. Other launchers have their own setting for this |

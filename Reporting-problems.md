# Reporting problems

Something not working? First check the [tested apps](Tested-apps) to see how a game has done so far. Then open an issue on [wine-pogue](https://github.com/geoffwoollams/wine-pogue/issues) (or on [Pogue](https://github.com/geoffwoollams/pogue/issues) for problems with Pogue itself).

Using Pogue? Its game sidebar has **Copy problem report**, with everything below ready to paste. See Pogue's [Troubleshooting](https://github.com/geoffwoollams/pogue/wiki/Troubleshooting).

## Getting a log

Wine writes its log to the terminal (stderr):

- **Lutris, Heroic, Bottles**: the launcher's own log for the game.
- **A terminal**: save it to a file:

  ```bash
  WINEPREFIX=~/Games/prefixes/my-game wine Game.exe 2>&1 | tee ~/game.log
  ```

When a program crashes, Wine writes a backtrace into the same log.

A release logs errors only. For the full log, which is usually what's needed:

```bash
WINEDEBUG=err+all,fixme+all,+twinapi wine Game.exe 2>&1 | tee ~/game.log
```

Full logs can be large and slow the game down, so only turn them on while you look into a problem.

## Debug channels worth turning on

Add these to `WINEDEBUG`, separated by commas:

| Channel | For |
|---|---|
| `+twinapi` | Store apps: the app host and the WinRT classes wine-pogue adds |
| `+webengine` | Web pages in apps: Electron's start, and the pages' script errors and console output. Add `+uwpweb` for Store apps' WebView, `+webview2` for WebView2, `+mshtml` for Internet Explorer's control |
| `+xgameruntime` | GDK games (Minecraft for Windows' GDK builds) |
| `+winevdm` | DOS games and Windows 3.x programs |
| `+win16rt` | Downloading the Windows 3.x runtimes and DOSBox-X |
| `+pogueoverlay` | The in-game menu |
| `+seh`, `+loaddll` | Wine's own: exceptions, and which DLLs load from where |

For Xbox Live, `WINE_UWP_XBL_LOG=1` lists each request the offline Xbox Live answers, and with what.

Example, a Store app with a web view that stays blank:

```bash
WINEDEBUG=err+all,fixme+all,+twinapi,+webengine,+uwpweb wine Game.exe 2>&1 | tee ~/game.log
```

## Things worth checking first

- **An old runner?** In releases up to 12.0-rc3-pogue19, web pages in a game needed the `-gecko` runner, and 32-bit apps, DOS and Windows 3.x games didn't run on `-64only`. Newer ones have one runner that does it all.
- **A web page that stays blank?** See [Web pages in apps](Web-pages-in-apps#troubleshooting).
- **The right executable?** Some packages carry more than one. The log names the right one when you've picked another.
- **Changed files?** Wine checks a Store app's executables and DLLs against the package's own list as it first starts, and names in the log any that were changed or added after install. You can check every file yourself:

  ```bash
  python3 ~/path/to/wine-<version>/share/wine/uwp/uwptool.py verify ~/Games/UWP/Game
  ```

- **A missing framework?** The log says which one; see [Store apps without Pogue](Store-apps-without-Pogue#frameworks).
- **The latest release?** Try the newest [release](https://github.com/geoffwoollams/wine-pogue/releases) before reporting.

## What to put in an issue

- **wine-pogue's version**: `~/path/to/wine-<version>/bin/wine --version`, and where it came from (Pogue, or the release archive).
- **The game**: its name and version, and for a Store app its package name (the folder's name, or `uwptool.py info`); what kind of package it came from (`.appx`, `.msixbundle`, `.xap`, a GDK game's folder, a DOS or Windows 3.x program).
- **How you started it**: Pogue, Lutris, Heroic, Bottles, Steam or a terminal, and any options you set.
- **Your system**: distribution, graphics card and driver (Mesa or NVIDIA's, and their versions), desktop (X11 or Wayland), and the controller if it's about input.
- **What happened**, and what you expected: the steps to get there.
- **The log**, as a file attached to the issue rather than pasted in. Look through it first: it can contain your user name and folder names.

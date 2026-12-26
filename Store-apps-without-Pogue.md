# Store apps without Pogue

Pogue sets Store apps up for you. Without it, all wine-pogue needs is the app's **unpacked package folder** (the folder with `AppxManifest.xml`): start the app's executable in it with the runner's `bin/wine`, and Wine does the rest as it starts.

The examples below use `RUNNER` for the runner's folder, for example:

```bash
RUNNER=~/.local/share/lutris/runners/wine/wine-12.0-rc3-pogue20
```

## Unpacking a package

An `.appx`, `.msix`, `.appxbundle` or `.msixbundle` is a zip file. Unpack it with the runner's own helper, `uwptool.py`:

```bash
python3 "$RUNNER/share/wine/uwp/uwptool.py" extract-package ~/Downloads/Game.msixbundle ~/Games/UWP
```

The two arguments are the package file and the folder to unpack into. It:

- unpacks into `<folder>/<package name>` (for example `~/Games/UWP/Microsoft.MinecraftUWP`) and prints that folder on its last line;
- picks the right package out of a bundle (x64 first, then x86, then neutral), with the resource packages that suit your PC;
- keeps the files' real names (a plain `unzip` leaves some percent-encoded, such as `edit%400.5x.png`);
- replaces an older version already in that folder, and does nothing if the same version is there.

It also takes a Windows Phone `.xap`, and a GDK game's folder (or a zip of it) as Windows installed it. Encrypted Store downloads (`.eappx`, `.emsix`, `.msixvc`) can't be used. You need to own the app: wine-pogue treats it as licensed because there is no Store client to ask.

To see which executable to start:

```bash
python3 "$RUNNER/share/wine/uwp/uwptool.py" info ~/Games/UWP/Microsoft.MinecraftUWP
```

It prints the package name and the executable its manifest names, separated by a tab.

## Starting it

```bash
WINEPREFIX=~/Games/prefixes/minecraft "$RUNNER/bin/wine" ~/Games/UWP/Microsoft.MinecraftUWP/Minecraft.Windows.exe
```

The first time an app starts (and after it's updated), Wine:

- finds the framework packages it depends on (see below), and downloads the public ones that are missing;
- registers the app's WinRT classes from its manifest, and applies the runner's settings for known apps;
- links any percent-encoded file names under their real names;
- checks the app's executables and DLLs against the package's own list (`AppxBlockMap.xml`), naming any changed or added after install in the log.

Its saves go in the prefix, where Windows keeps them: `drive_c/users/<you>/AppData/Local/Packages/<package family name>/` (`LocalState` for its files, `Settings` for its settings). Back that folder up if you care about it.

## One prefix per version

Keep each version of a game in a folder and a prefix of its own, so their saves and settings stay apart. `extract-package` replaces an older version in the same folder, so unpack each version somewhere else:

```bash
python3 "$RUNNER/share/wine/uwp/uwptool.py" extract-package Minecraft-1.21.114.1.appx ~/Games/UWP/1.21.114
python3 "$RUNNER/share/wine/uwp/uwptool.py" extract-package Minecraft-1.19.83.1.appx ~/Games/UWP/1.19.83

WINEPREFIX=~/Games/prefixes/minecraft-1.21.114 "$RUNNER/bin/wine" ~/Games/UWP/1.21.114/Microsoft.MinecraftUWP/Minecraft.Windows.exe
WINEPREFIX=~/Games/prefixes/minecraft-1.19.83  "$RUNNER/bin/wine" ~/Games/UWP/1.19.83/Microsoft.MinecraftUWP/Minecraft.Windows.exe
```

For Minecraft, Pogue's wiki has a whole guide: [Minecraft Bedrock](https://github.com/geoffwoollams/pogue/wiki/Minecraft-Bedrock).

## Your Xbox player

Games see you signed in to Xbox Live as an offline player; nothing reaches Microsoft. Set its name and picture with:

```bash
export WINE_UWP_GAMERTAG=Steve
export WINE_UWP_GAMERPIC=~/Pictures/me.png
```

Without `WINE_UWP_GAMERTAG`, the name is the first name from your account's full name, or else your Linux user name with a capital first letter. It is also Minecraft's LAN name. The player's ID is made from your user name (or this setting) and the computer's name, so two people on the same LAN don't clash. More Xbox Live settings are in [Options](Options#network-and-xbox-live).

## Frameworks

Most apps depend on framework packages: `Microsoft.VCLibs`, .NET Native, WinUI. They aren't in the runner. Wine looks for them in:

1. `~/.local/share/wine-pogue/frameworks`, the shared store (Pogue uses the same one, so frameworks it has are ready);
2. the prefix's `C:\Program Files\WindowsApps`.

The first time one is missing, Wine takes it from the game's `redist` folder, or downloads Microsoft's public copy into the store (this needs `python3`). The launcher's log says so.

To download every public framework at once (for an [offline machine](Offline-machines), say):

```bash
python3 "$RUNNER/share/wine/uwp/uwptool.py" fetch-frameworks ~/.local/share/wine-pogue/frameworks
```

For a framework Microsoft doesn't publish, copy it from a Windows PC (from `C:\Program Files\WindowsApps`) and import it into the store. The source can be an unpacked package folder, an `.appx`/`.msix`, or a folder of either:

```bash
python3 "$RUNNER/share/wine/uwp/uwptool.py" import-frameworks ~/Downloads/Microsoft.UI.Xaml.2.7_x64 ~/.local/share/wine-pogue/frameworks
```

`mrt100.dll`, the part of .NET Native that Windows keeps in `System32`, is built into wine-pogue's Wine. The VC++ runtime always comes from the `Microsoft.VCLibs` framework, so a replaced `vcruntime140_app.dll` in the game's folder isn't used.

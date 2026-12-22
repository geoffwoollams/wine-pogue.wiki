# Other launchers

wine-pogue is an ordinary Wine runner, so any launcher that lets you pick your own Wine build can use it. There is nothing to set up for Store apps: Wine reads the app's `AppxManifest.xml` itself as it starts, finds the frameworks it needs and applies the app's settings.

If you'd rather not do any of this by hand, [Pogue](https://github.com/geoffwoollams/pogue) does it for you, and can also show your Steam, Lutris, Heroic and Bottles games in its library.

## Which runner to download

Each [release](https://github.com/geoffwoollams/wine-pogue/releases) has one runner for each kind of computer, with everything in it. Each archive holds one folder, which is the name launchers list it under.

| Archive | Folder | For |
| --- | --- | --- |
| **`wine-pogue-runner-x86_64.tar.xz`** | `wine-<version>` | x86-64 computers (nearly every PC, and the Steam Deck): 64-bit, 32-bit and ARM apps, DOS and Windows 3.x games, with web pages in apps (WebView, WebView2, some games' ads) |
| `wine-pogue-runner-aarch64.tar.xz` | `wine-<version>-aarch64` | ARM64 (aarch64) computers: the same apps, x86 ones through FEX. Tested only under emulation so far, never on a real ARM64 computer. DOS games don't run on it yet: there is no DOSBox-X build for ARM64 |

`<version>` is the release, for example `wine-12.0-rc2-pogue18`. A `.sha256` file sits beside each archive.

Releases up to 12.0-rc3-pogue19 had three runners: a standard one, `-gecko` for web pages, and `-64only`. The one runner replaces them all.

Wine Gecko isn't needed: Electron, in the runner, shows web pages. wine-pogue doesn't offer to download Wine Mono when it's missing. Set `WINE_UWP_ADDON_DOWNLOAD=1` to get that dialog back.

## What every launcher needs

- **The game's executable.** For a Store app, the one in its unpacked package folder (the folder with `AppxManifest.xml`) that its manifest names, for example `GearGame/Binaries/UWP64/GearGame.exe` for Gears of War 4. Packed `.appx`/`.msix` files and bundles must be unpacked first: see [Store apps without Pogue](Store-apps-without-Pogue). If you pick the wrong one, the launcher's log names the right one.
- **A Wine prefix of the game's own.** Its saves are kept there.
- **Leave the launcher's DXVK and VKD3D settings as they are.** For Store apps wine-pogue always uses its own DXVK and vkd3d-proton, even when a launcher installed its own into the prefix (a launcher's DXVK can't draw into a UWP window).
- **Nothing for the in-game menu or controllers.** The menu (View and B, or Shift+Esc) and controller support are part of wine-pogue's Wine, so they work from any launcher. You can give the menu the game's name and icon with `WINE_OVERLAY_TITLE` and `WINE_OVERLAY_ICON` in the launcher's environment variables (see [Options](Options#in-game-menu)).
- **Options** go in the launcher's environment variables for the game. They win over the defaults the runner carries for known apps.

Updating: extract the new release beside the old one (each has its own version in its folder name), pick it in the game's settings, then delete the old folder.

## Lutris

Lutris lists every folder in its Wine runners folder:

- the usual Lutris: `~/.local/share/lutris/runners/wine`
- the Flatpak Lutris: `~/.var/app/net.lutris.Lutris/data/lutris/runners/wine`

```bash
mkdir -p ~/.local/share/lutris/runners/wine
curl -L https://github.com/geoffwoollams/wine-pogue/releases/latest/download/wine-pogue-runner-x86_64.tar.xz | tar -xJ -C ~/.local/share/lutris/runners/wine
```

Restart Lutris so it lists the new version, then add the game:

1. **+** → **Add locally installed game**, and pick **Wine** as the runner.
2. **Game options**: the game's executable, and a **Wine prefix** folder of the game's own (otherwise Lutris shares `~/.wine`).
3. **Runner options**: **Wine version** `wine-<version>`. Leave DXVK, VKD3D and D3D Extras as they are.
4. Options such as `WINE_CORE_WINDOWED=1` go in **System options**, **Environment variables**.

## Heroic

Heroic lists the folders in its Wine tools folder:

- the usual Heroic: `~/.config/heroic/tools/wine`
- the Flatpak Heroic: `~/.var/app/com.heroicgameslauncher.hgl/config/heroic/tools/wine`

```bash
mkdir -p ~/.config/heroic/tools/wine
curl -L https://github.com/geoffwoollams/wine-pogue/releases/latest/download/wine-pogue-runner-x86_64.tar.xz | tar -xJ -C ~/.config/heroic/tools/wine
```

Restart Heroic, then **Add Game** (the **+** in the library), choose **Windows** and the game's executable, and in the game's settings pick `wine-<version>` as its **Wine version**. Options go in the game's environment variables (in its advanced settings).

## Bottles

Bottles keeps its runners in:

- the usual Bottles: `~/.local/share/bottles/runners`
- the Flatpak Bottles: `~/.var/app/com.usebottles.bottles/data/bottles/runners`

```bash
mkdir -p ~/.var/app/com.usebottles.bottles/data/bottles/runners
curl -L https://github.com/geoffwoollams/wine-pogue/releases/latest/download/wine-pogue-runner-x86_64.tar.xz | tar -xJ -C ~/.var/app/com.usebottles.bottles/data/bottles/runners
```

Restart Bottles, then in the bottle's settings choose `wine-<version>` as its **Runner**, and add the game's executable to the bottle. Options go in the bottle's environment variables.

> Not tested here: Bottles' menus change between versions, so the names above may differ in yours. The Flatpak Bottles can only see the folders it has been given access to, so keep the game somewhere it can reach (or give it access with Flatseal).

## Faugus Launcher

Faugus Launcher starts games through umu-launcher with Proton builds, and as far as we know it has no setting for a plain Wine build such as wine-pogue. wine-pogue isn't a Proton build (see [Wine and Proton](Wine-and-Proton)), so it won't appear in its list of runners.

> Not tested here. If your version of Faugus can use a custom Wine, the steps are the same as for the launchers above. Otherwise use Pogue, another launcher, or a script (as for Steam below).

## Steam, as a non-Steam game

Steam can't use wine-pogue as a compatibility tool (those are Proton builds), but it can start a small script that runs wine-pogue, as a non-Steam game. This also puts the game in Steam's library for Gaming Mode on a Steam Deck (see [Steam Deck](Steam-Deck)).

1. Extract a runner somewhere of your own:

   ```bash
   mkdir -p ~/Games/runners
   curl -L https://github.com/geoffwoollams/wine-pogue/releases/latest/download/wine-pogue-runner-x86_64.tar.xz | tar -xJ -C ~/Games/runners
   ls ~/Games/runners    # shows the folder's name, wine-<version>
   ```

2. Write a script for the game, for example `~/Games/my-game.sh`:

   ```bash
   #!/bin/bash
   export WINEPREFIX="$HOME/Games/prefixes/my-game"
   # options go here, for example:
   # export WINE_OVERLAY_TITLE="My Game"
   exec "$HOME/Games/runners/wine-<version>/bin/wine" "$HOME/Games/UWP/MyGame/MyGame.exe"
   ```

   ```bash
   chmod +x ~/Games/my-game.sh
   ```

3. In Steam: **Games** → **Add a Non-Steam Game to My Library…** → **Browse…**, show all files, and pick the script.
4. Leave the shortcut's **Compatibility** setting off: the script runs wine-pogue itself, and forcing Proton on it would run the script through Proton instead.

The in-game menu (View and B) works there, in Gaming Mode too. With Steam Input on, see the notes in [Controllers and the in-game menu](Controllers-and-the-in-game-menu#steam-input).

> The script approach follows from how Steam runs non-Steam games; it isn't something wine-pogue does for you. Pogue's **Add to Steam** makes these shortcuts with the game's artwork, if you'd rather not.

## A terminal, or anything else

```bash
WINEPREFIX=~/Games/prefixes/my-game ~/path/to/wine-<version>/bin/wine /path/to/Game/Game.exe
```

wine-pogue needs Vulkan and `python3` wherever it runs. See the [README's requirements](https://github.com/geoffwoollams/wine-pogue#requirements).

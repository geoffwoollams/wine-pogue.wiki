# Steam Deck

The easiest way to play on a Steam Deck is [Pogue](https://github.com/geoffwoollams/pogue): it works entirely with the Deck's controls, and its **Add to Steam** puts games in Steam's library for Gaming Mode. See Pogue's [Getting started](https://github.com/geoffwoollams/pogue/wiki/Getting-started#steam-deck-and-steams-gaming-mode).

This page is for using wine-pogue on its own, as a non-Steam game.

## What works in Gaming Mode

- **The in-game menu.** View and B open it over the game, as Steam's own menu opens, with the time and the Deck's battery. It fits the Deck's 1280x800 screen.
- **Controllers.** Store, phone, DOS and Windows 3.x games all play with the Deck's controls. DOS games use the Deck's own controller layout, so the D-pad, bumpers, View and Menu press the right keys.
- **No doubled presses on the desktop.** In Desktop Mode, Steam types keys and moves the mouse for the controller; wine-pogue drops that input when it comes with the controller's own, so menus don't move twice. See [Steam Input](Controllers-and-the-in-game-menu#steam-input).

## Setting a game up

Do this in **Desktop Mode**.

1. Download and extract a runner (the standard one plays everything except web views; see [Other launchers](Other-launchers#which-runner-to-download)):

   ```bash
   mkdir -p ~/Games/runners
   curl -L https://github.com/geoffwoollams/wine-pogue/releases/latest/download/wine-pogue-runner-x86_64.tar.xz | tar -xJ -C ~/Games/runners
   ls ~/Games/runners    # the folder's name, wine-<version>
   ```

2. Put the game somewhere in your home folder. A Store app must be unpacked first: see [Store apps without Pogue](Store-apps-without-Pogue).

3. Write a script that starts it, for example `~/Games/my-game.sh`:

   ```bash
   #!/bin/bash
   export WINEPREFIX="$HOME/Games/prefixes/my-game"
   export WINE_OVERLAY_TITLE="My Game"
   exec "$HOME/Games/runners/wine-<version>/bin/wine" "$HOME/Games/MyGame/Game.exe"
   ```

   ```bash
   chmod +x ~/Games/my-game.sh
   ```

   Start it once from the desktop to check it works, and to let Wine make the prefix.

4. In Steam: **Games** → **Add a Non-Steam Game to My Library…** → **Browse…**, show all files, and pick the script. Leave its **Compatibility** setting off: the script runs wine-pogue itself.

5. Back in Gaming Mode, the game is in your library under **Non-Steam**.

> These steps follow from how Steam runs non-Steam games and haven't been tested step by step with wine-pogue alone. Pogue's **Add to Steam** does the same for you, with the game's artwork.

## Tips

- DOS games and Windows 3.x programs need the standard runner (or the Gecko one), not `-64only`.
- For a DOS game, the [options](Options#dos-games) go in the script with `export`, for example `export WINEDOSBOX_SHADER=none`.
- Games start full screen. The title bar that slides down from the top, and the in-game menu's **Quit Game**, close games that have no way out of their own.
- wine-pogue needs a Vulkan driver, which SteamOS has.

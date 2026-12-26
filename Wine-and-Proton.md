# Wine and Proton

## wine-pogue and upstream Wine

wine-pogue is upstream Wine (the release named in its version: `wine-12.0-rc3-pogue20` is Wine 12.0-rc3) with wine-pogue's patches on top, so it runs ordinary Windows programs too. What it adds:

- **Store apps.** Microsoft Store (UWP) and Windows 8 apps start straight from their unpacked package, with the app host they expect, thousands of WinRT classes Wine lacks, their licence answered on your PC, Live tiles, and their framework packages found or downloaded. WinUI 2 is supported and WinUI 3 is in progress.
- **Xbox Live, offline.** Games see you signed in as your own offline Xbox player; nothing reaches Microsoft. GDK games such as Minecraft for Windows get the game runtime they need (`xgameruntime.dll`) and GameInput.
- **Windows Phone games**, Silverlight and XNA included, and **ARM-only apps** on x86 PCs through an ARM JIT.
- **Old games' online parts.** Steam, GOG Galaxy, Games for Windows Live, GameSpy and DirectPlay are answered on your PC, and players on your network find each other: see [Playing old games together](Playing-old-games-together).
- **A title bar and in-game menu on ordinary Windows programs** too.
- **Old games done properly.** DOS games run in wine-pogue's own DOSBox-X instead of a DOSBox you install yourself; Windows 3.x programs are shown full screen and scaled up, on a 256-colour display, with MIDI music through a built-in synthesizer and their runtimes downloaded, and bugs in Wine's 16-bit support that broke games are fixed.
- **One title bar and one in-game menu** for every kind of game, and controller support everywhere, including games that only know the keyboard and mouse.
- **DXVK and vkd3d-proton built in**, so Direct3D 10, 11 and 12 run on Vulkan with nothing to install into the prefix. For Store apps wine-pogue always uses its own copies (DXVK patched to draw into a Store app's window), even when a launcher installed others.
- **Audio and video built in** with FFmpeg, so no GStreamer plugins are needed.
- **Today's web in apps.** WebView, WebView2, Windows Phone's WebBrowser and Internet Explorer's control show their pages with Electron (Chromium), H.264 video included, instead of Wine Gecko. It's in the runner: see [Web pages in apps](Web-pages-in-apps).
- **No Mono dialog.** wine-pogue doesn't offer to download Wine Mono when it's missing (`WINE_UWP_ADDON_DOWNLOAD=1` brings the dialog back).

Everything wine-pogue adds is listed in the [README](https://github.com/geoffwoollams/wine-pogue#what-wine-pogue-adds-to-wine), and every option in [Options](Options).

## wine-pogue and Proton

Proton is Valve's Wine for Steam games, and GE-Proton a community build of it. wine-pogue isn't a Proton build: it's a plain Wine runner, started with `bin/wine`, with no `proton` script and no Steam runtime. So:

- Steam can't pick it as a compatibility tool; add a game as a non-Steam game with a script instead ([Other launchers](Other-launchers#steam-as-a-non-steam-game)).
- Launchers that only run Proton builds (through umu-launcher, say) won't list it as a runner.
- Lutris, Heroic, Bottles and a terminal use it like any other Wine.

wine-pogue does take some parts from GE-Proton, unmodified: vkd3d-proton's D3D12 DLLs and the `wintypes.dll` and `windows.storage.dll` the runners ship. Its FFmpeg media support was ported from GE-Proton's, along with some of its controller, keyboard and game fixes.

For an ordinary Windows game that runs better on Proton, Pogue can run it with Proton through `umu-run` instead of wine-pogue. Store apps, phone games, DOS and Windows 3.x games need wine-pogue.

## Sharing prefixes

Give wine-pogue prefixes of its own, one per game (or per version of a game). That keeps saves apart and means no other Wine changes what wine-pogue set up.

- **A prefix made by another Wine** (a Lutris game's, say) can be run with wine-pogue: like any newer Wine, it brings the prefix up to its own version the first time. Using that prefix with the older Wine again afterwards isn't something wine-pogue is tested for.
- **A Proton prefix** (Steam's `compatdata/<id>/pfx`) belongs to Proton, which manages it itself. Don't point wine-pogue at one.
- **One prefix, several wine-pogue releases** is fine: each update brings the prefix up to date as the game next starts.

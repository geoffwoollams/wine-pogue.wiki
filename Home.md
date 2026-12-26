# wine-pogue

*Your games, forever.*

wine-pogue is a patched Wine 12 for Linux that runs Windows software from every era: DOS games, Windows 3.x programs, Windows 95 and 98 games, Microsoft Store (UWP) and Windows 8 apps, Windows Phone games and GDK games such as Minecraft for Windows. DXVK and vkd3d-proton are built in, DOS games run in wine-pogue's own DOSBox-X, and every game gets the same in-game menu and controller support. Games start from their own files on your PC, offline, with no Store or Microsoft account involved.

**Just want to play?** Use [Pogue](https://github.com/geoffwoollams/pogue), wine-pogue's own game library. It downloads wine-pogue, keeps it up to date and sets games up for you. Its wiki is at [github.com/geoffwoollams/pogue/wiki](https://github.com/geoffwoollams/pogue/wiki).

This wiki is for using wine-pogue on its own: in another launcher, from a terminal, or on a Steam Deck without Pogue.

Downloads are on the [releases page](https://github.com/geoffwoollams/wine-pogue/releases).

## Running games without Pogue

- [Other launchers](Other-launchers): Lutris, Heroic, Bottles, Faugus Launcher and Steam
- [Store apps without Pogue](Store-apps-without-Pogue): unpacking a package and starting it with `bin/wine`
- [DOS and Windows 3.x](DOS-and-Windows-3x): winevdm, DOSBox-X and the Windows 3.x runtimes
- [Steam Deck](Steam-Deck): Gaming Mode with wine-pogue alone
- [Offline machines](Offline-machines): downloading everything ahead of time

## Playing

- [Controllers and the in-game menu](Controllers-and-the-in-game-menu)
- [Web pages in apps](Web-pages-in-apps): Electron in place of Wine Gecko
- [Playing old games together](Playing-old-games-together): Steam, GOG, Games for Windows Live, GameSpy and DirectPlay, offline and on your network
- [Options](Options): every `WINE_*` and `WINEDOSBOX_*` setting
- [Tested apps](Tested-apps): what has been tried so far

## Help

- [Reporting problems](Reporting-problems): logs, debug channels and what to put in an issue
- [Wine and Proton](Wine-and-Proton): how wine-pogue differs, and sharing prefixes


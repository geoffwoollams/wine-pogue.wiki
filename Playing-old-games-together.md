# Playing old games together

Many Windows games expect a service that may be out of reach, or gone: Steam, GOG Galaxy, Games for Windows Live, GameSpy. wine-pogue answers them on your computer, so those games can start offline, and players on your network can find each other. There is nothing to install: it is part of wine-pogue's Wine, from Pogue or any launcher.

None of this removes or bypasses copy protection, and you need your own copy of each game. A game protected by something that checks with a server of its own still won't start. Not every game that uses these services has been tried.

## Who you can play with

Other **wine-pogue** players on your network. Nothing goes to Steam, GOG or Microsoft, and you can't join people playing through the real services. Everyone needs the same game in the same version.

## Steam

A game that uses Steam's library (`steam_api.dll` or `steam_api64.dll`, 32-bit or 64-bit) starts without Steam running. You are a signed-in, online Steam user with your offline gamertag, who owns the game and all its DLC.

- **Friends** are the other wine-pogue players on your network with a Steam game running.
- **Multiplayer**: lobbies, invitations, the game's server list, and Steam's networking work between you. Host and join from the game's own menus. An invitation arrives as a question window (there is no Steam overlay).
- **Saves**: cloud saves, stats, achievements and leaderboards are kept in `~/.local/share/wine-pogue/steam/<app id>/`. Nothing is sent or shown to anyone. Back that folder up with your saves.

The app id comes from the game's `steam_appid.txt`, or `SteamAppId` or `SteamGameId` in its environment.

A game whose program is wrapped in SteamStub, or another protection that checks with Steam itself, won't start this way. To run a game through a real Steam client instead, set `WINE_UWP_STEAM_FAKE=0` (Pogue's **Use the real Steam**).

## GOG Galaxy

A game that uses GOG Galaxy starts without the Galaxy client. wine-pogue's own `galaxy.dll` / `galaxy64.dll` are used instead of the game's copies.

- **Multiplayer**: lobbies and the game's data travel between wine-pogue players on the network.
- **Saves**: stats and achievements are kept in `~/.local/share/wine-pogue/gog/`. Cloud saves do nothing, so the game's ordinary save files are the ones to keep.
- **DLC** counts as installed only when its `goggame-<id>.info` file is in the game's folder.
- No friends list or leaderboards.

`WINE_UWP_GOG_FAKE=0` goes back to the game's own files.

## Games for Windows Live

For PC games of about 2008 to 2014 that use `xlive.dll`. You are signed in to a local profile under your offline gamertag. Profile settings and achievements are kept in `~/.local/share/wine-pogue/gfwl/<program>/`, protected saves work, and sessions are found between wine-pogue players on the network.

wine-pogue's `xlive.dll` is used when the game has none of its own. If the game's folder has an `xlive.dll`, or Microsoft's Games for Windows Live was installed into its prefix, choose wine-pogue's in the game's environment variables:

```bash
WINEDLLOVERRIDES=xlive=b
```

Downloadable content and licence checks of the game are not answered.

## GameSpy

Hundreds of older games used GameSpy for their server lists, which closed in 2014. wine-pogue answers in its place: a game hosted by one player appears in the other players' in-game server browser on the same network, and joining works. Unreal games' own master servers are not answered.

## DirectPlay

Games of the late 1990s and early 2000s often used Windows' DirectPlay. Choose the TCP/IP (or IPX) connection in the game. One player hosts and the others find the game on the network. It works with DirectPlay's older and newer (DirectPlay 8) forms, DirectPlay Voice included, and a session that allows it goes on when the host leaves.

Many such games let you type the host's address, which also works over a VPN.

When you **host** a DirectPlay game and your router has UPnP, wine-pogue asks it to forward the game's ports, so people outside your network can join. To stay private, turn UPnP off on the router, or block the network with `WINE_UWP_BLOCK_NET=1` (which also stops play on your network).

## DOS games

DOS games with IPX multiplayer use DOSBox-X's tunnel: see [Network play (IPX)](DOS-and-Windows-3x#network-play-ipx).

## Discord

A game that expects Discord finds a stand-in that answers its calls and does nothing with them, so it doesn't wait or retry. Nothing is sent to Discord.

## Over the internet

Players on different networks need a VPN or tunnel that passes broadcasts, so the games can find each other. Games that ask for the host's address don't need that.

## If you don't find each other

1. Check you are on the same network (a guest Wi-Fi often keeps devices apart).
2. Let these through the computer's firewall:

   | For | Ports |
   |---|---|
   | Steam games | UDP 47624, and the TCP ports the game opens |
   | GOG games | UDP 47641, and TCP links between the players |
   | Games for Windows Live | UDP 47640, and the game's own ports |
   | GameSpy games | UDP 47592, and the game's own ports |
   | DirectPlay | UDP 47624, TCP and UDP 2300 to 2400 |

3. Check `WINE_UWP_BLOCK_NET` isn't set for the game.
4. See [Reporting problems](Reporting-problems) for a log.

Every switch is listed in [Options](Options#old-games-online-services). To show another name to the others, set `WINE_UWP_GAMERTAG`.

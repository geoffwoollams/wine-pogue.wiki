# Web pages in apps

Many Windows programs show web pages inside their own window: a news feed, a sign-in or help page, a shop, an advert, a whole game. wine-pogue shows them with [Electron](https://www.electronjs.org), which has Chromium, the engine of Chrome, inside. It runs unseen beside the program: it has no window of its own, and the page is drawn in the program's window, where the mouse, touch, pens, the keyboard, input methods and controllers work on it.

There is nothing to set up. Electron is in the runner, from Pogue, Lutris, Heroic or a terminal alike.

## What used Wine Gecko before

Wine shows web pages with Wine Gecko, an add-on it offers to download, built on the Firefox engine of 2016. Releases up to 12.0-rc3-pogue19 did the same, and only their `-gecko` runner had it. wine-pogue now shows all of these with Electron:

| In the program | Where you meet it |
|---|---|
| **WebView** | Store (UWP) and Windows 8 apps and games |
| **WebView2** | Newer Store apps, WinUI 2 apps, and ordinary Windows programs that use Edge's web view. No Edge is needed |
| **WebBrowser** | Windows Phone apps and games |
| **Internet Explorer's control** | Older programs, installers, help files (`.chm`) and HTML applications (`.hta`) |

## What you gain

- **Today's web.** Pages made for current browsers work in web views.
- **Video and sound.** H.264 and AAC, the formats most web video uses, play in the page.
- **No Gecko question.** wine-pogue doesn't look for Wine Gecko or offer to download it.
- **More of a browser.** Downloads, dialogs, file choosers, cookies, PDFs, printing, and in WebView2 a find bar (Ctrl+F or F3).
- **A process of its own.** Pages run outside the program, in Chromium's sandbox.
- **Updates on their own.** A newer Electron reaches you without waiting for a new wine-pogue.

## What is different, or doesn't work

- **Internet Explorer's control keeps Internet Explorer's scripting.** The page is drawn by Chromium, but its scripts run in Wine's JScript and VBScript, as the programs that use it expect. A current web site opened in it may not work, as in Windows' old control.
- **Copy-protected streaming video** (DRM) doesn't play: Electron has no module for it.
- **Video is decoded by the processor**, not the graphics card, so long or large films in a web page use more power.
- **Edge itself isn't there.** WebView2 is wine-pogue's own, with nearly all of what WebView2 apps use; what only Edge has isn't part of it.
- **Memory.** Each program that shows a page has an Electron of its own running.
- **Accessibility tools** don't see inside the page.

## Size and computer

Electron takes about 275 MB in the runner (`share/wine/electron`). It needs some libraries that a desktop Linux normally has: GTK 3, NSS, ALSA, CUPS's client library and Mesa's GBM.

## Keeping Electron up to date

The runner carries one Electron. When wine-pogue's [list of downloads](Offline-machines#downloadstxt) names a newer one, it is fetched in the background the next time a program shows a web page (Pogue also does it at setup). It is checked against its SHA-256, kept in `~/.local/share/wine-pogue/electron`, and older fetched copies are removed once nothing uses them. A download that fails is tried again a day later, and the one you have stays in use.

`WINE_NO_RUNTIME_DOWNLOADS=1` keeps to what you already have.

## Privacy and safety

- **Sandbox.** Pages run in Chromium's sandbox. Some Linux systems don't let a program make one (Ubuntu 23.10 and newer can be set that way). Electron then starts without it, and the log says `the web engine runs without Chromium's sandbox`.
- **No traffic of its own.** Chromium's background requests are switched off: no sync, no component updates, no crash reports, no spelling dictionaries. What goes over the network is what the program's pages ask for.
- **Telemetry** servers are refused to web views (`WINE_UWP_WEB_BLOCK` adds addresses; `0` refuses nothing).
- **Ads.** `WINE_UWP_BLOCK_ADS=1` (Pogue's **Block ads**) keeps ad servers from pages too.
- **Offline.** With `WINE_UWP_BLOCK_NET=1`, pages reach nothing beyond your computer.
- **Local files.** A page from the internet doesn't get at your files, or at the app's data folders.
- **Links** a page opens outside the program go to your browser or the program that handles them: web and mail addresses, and protocols a program registered, never a file on your disk.

## Where pages keep their data

Cookies, storage and caches stay on your computer, in the game's prefix (`drive_c/users/<you>/AppData/Local/`):

| Page | Folder |
|---|---|
| WebView and WebBrowser in a Store or phone app | `Packages/<package family name>/AC/WebEngine` |
| WebView in an ordinary program | `wine-pogue/WebEngine/<program>` |
| WebView2 in a Store app | `Packages/<package family name>/LocalState/EBWebView` |
| WebView2 in an ordinary program | `<program>.exe.WebView2/EBWebView` beside the program |
| Internet Explorer's control | the prefix's Internet Explorer cookies and cache, as before |

A WebView2 app can choose its own folder, and `WEBVIEW2_USER_DATA_FOLDER` sets one for it. To forget what pages have stored, close the program and delete the folder.

## Options

Set them like any other [option](Options).

| Variable | Effect |
|---|---|
| `WINE_UWP_WEB_BLOCK=name;name` | More web addresses web views refuse (a name matches its subdomains); `0` refuses nothing |
| `WINE_UWP_WEB_USER_AGENT=...` | The user agent web views send and report (default: the one Windows' WebView sends) |
| `WINE_UWP_WEBVIEW2=package` | Leave WebView2 to the app's own library instead of wine-pogue's |
| `WINE_UWP_ELECTRON=/path/to/folder` | Use another Electron: the unpacked folder of an official Linux build, with its `electron` program and `version` file. Nothing is downloaded then |
| `WINE_UWP_WEBENGINE_ANGLE=none` | Draw web views without the graphics card |
| `WINE_UWP_WEBENGINE_SWITCHES="--proxy-server=..."` | Extra Chromium switches for web views. Only switches that change how pages load and show are passed on |
| `WINE_UWP_WEBENGINE_ANY_GPU=1` | On a computer with an NVIDIA card and another one, pages are drawn on the other. This allows either |
| `WINE_UWP_WEBENGINE_NO_SANDBOX=1` | Start Electron without Chromium's sandbox. Only for finding out whether the sandbox is the trouble |

## Troubleshooting

### A page stays blank

1. **Get a log** with web pages in it (see [Reporting problems](Reporting-problems)):

   ```bash
   WINEDEBUG=err+all,+webengine,+uwpweb wine Game.exe 2>&1 | tee ~/web.log
   ```

   Use `+webview2` for WebView2 and `+mshtml` for Internet Explorer's control. Script errors and the page's console output are in it.
2. **`the web engine does not start`**: a system library Electron needs is probably missing (see [above](#size-and-computer)). `ldd ~/path/to/wine-<version>/share/wine/electron/electron | grep "not found"` names it.
3. **Offline or blocked?** Check `WINE_UWP_BLOCK_NET`, `WINE_UWP_BLOCK_ADS` and `WINE_UWP_WEB_BLOCK` in the game's options. Many adverts and online pages also just have no server any more.
4. **Graphics.** Try `WINE_UWP_WEBENGINE_ANGLE=none`.
5. **Internet Explorer's control**: `WINE_MSHTML_ENGINE_LOG=/tmp/page.log` writes what its Electron prints to a file.

### Video doesn't play

Copy-protected video doesn't. For other films, look for errors in the log above. A video that is a film file played by the game itself, not inside a web page, has nothing to do with Electron: Wine decodes it with FFmpeg.

## If you used the older runners

- **`-gecko`**: use the one runner. It shows web pages without Wine Gecko. In Lutris or Heroic, choose the new version in each game's settings; games and saves stay where they are.
- **`-64only` or the standard runner**: web pages that stayed empty there now show.
- **Pogue** moves your games to the one runner by itself.
- `WINE_UWP_WEB_ENGINE=gecko` no longer does anything: Gecko is gone from wine-pogue.

## Lutris, Heroic and offline computers

In Lutris and Heroic nothing needs setting: the runner has Electron in it. A computer that is never online uses the runner's own Electron. To give it a newer one that another computer fetched, copy `~/.local/share/wine-pogue/electron` across (see [Offline machines](Offline-machines)).

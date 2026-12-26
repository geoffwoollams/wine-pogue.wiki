# Offline machines

Once a game is set up, wine-pogue never needs the internet: licences and Xbox Live are answered on your PC. What it does download, the first time something needs it, is the runtimes games depend on. On a computer that's never online, fetch them ahead of time on one that is, and copy them over.

Using Pogue? Its [offline installer](https://github.com/geoffwoollams/pogue/wiki/Offline-installer) does all of this in one file.

## What wine-pogue downloads

| What | Who downloads it | Where it's kept |
|---|---|---|
| Framework packages (VC++ runtimes, .NET Native, WinUI, the Windows App Runtime ...) | `uwptool.py`, when an app needs one | `~/.local/share/wine-pogue/frameworks` |
| The .NET Core runtime and WinRT metadata (for .NET apps not compiled to native code) | `uwptool.py` | `~/.local/share/wine-pogue/frameworks/clr` |
| Cisco's OpenH264 (video recording when the GPU has no encoder) | `uwptool.py` | `~/.local/share/wine-pogue/frameworks/codecs` |
| The Windows 3.x runtimes (Visual Basic, Entertainment Pack libraries) | `win16rt` | `~/.cache/wine/win16`, then copied into each prefix |
| S3's and Creative's Windows 3.1 drivers (for Pogue's whole Windows 3.1) | `win16rt` | `~/.cache/wine/win16` |
| wine-pogue's DOSBox-X | `win16rt` | `~/.cache/wine/win16`, unpacked into `~/.local/share/wine-pogue/dosbox-x` |
| The runtimes older games ask for: Visual C++ 2005 to 2022 (MFC), Visual Basic 5/6 and its controls, NVIDIA PhysX legacy, Wine Mono, DirectX June 2010 | `uwptool.py`, when a game needs one | `~/.local/share/wine-pogue/frameworks` |
| A newer Electron than the runner's, when there is one (for [web pages](Web-pages-in-apps)) | `uwptool.py` | `~/.local/share/wine-pogue/electron` |
| `downloads.txt` | `win16rt` and `uwptool.py`, at most once a day | `~/.cache/wine-pogue/downloads.txt` |

Every file is checked against a known SHA-256 before it's used.

## Fetching everything ahead of time

On a computer with the internet, with a runner extracted (`RUNNER` is its folder):

```bash
RUNNER=~/Games/runners/wine-12.0-rc3-pogue20

# framework packages (x64, x86 and ARM), the .NET Core runtime, WinRT metadata, OpenH264,
# the older games' runtimes and a newer Electron when there is one
python3 "$RUNNER/share/wine/uwp/uwptool.py" fetch-frameworks ~/.local/share/wine-pogue/frameworks

# the Windows 3.x runtimes, DOSBox-X and the Windows 3.1 drivers
WINEPREFIX=~/Games/prefixes/retro "$RUNNER/bin/wine" 'C:\windows\syswow64\win16rt.exe' --all
```

`fetch-frameworks` skips anything the folder already has at that version or newer, and prints a line for each: `DOWNLOADED`, `HAVE` or `FAILED`.

Then copy these folders to the same places on the offline computer:

```text
~/.local/share/wine-pogue/frameworks
~/.local/share/wine-pogue/dosbox-x
~/.local/share/wine-pogue/electron
~/.cache/wine/win16
```

(the `electron` folder is only there when a newer one than the runner's was fetched), and the runner itself, of course. On the offline computer, set:

```bash
export WINE_NO_RUNTIME_DOWNLOADS=1
```

so `win16rt` uses only what's already downloaded and `downloads.txt` isn't fetched.

A framework only a Windows PC has (not published by Microsoft) can be copied from one and imported: see [Store apps without Pogue](Store-apps-without-Pogue#frameworks).

## downloads.txt

Where to find each file, and its checksum, is built into wine-pogue. On top of that, [`downloads.txt`](https://github.com/geoffwoollams/pogue-data/blob/main/downloads.txt) on the main branch of [pogue-data](https://github.com/geoffwoollams/pogue-data) can add other sources, replace a file that moved, or offer a newer DOSBox-X or Electron, without a new wine-pogue release. wine-pogue keeps an identical copy in its own repository for releases before pogue17, which only look there.

`win16rt` and `uwptool.py` fetch it at most once a day into `~/.cache/wine-pogue/downloads.txt`, try its sources first, and fall back to the built-in ones.

Each line is:

```text
<name> <version> <sha256> <min-pogue> <source> [<source> ...]
```

- **name**: what the file is: `dosbox-x`, `electron/x64`, a Windows 3.x archive by its file name (`vb3run.exe` ...), `framework/<package name>/<x64|x86|arm>`, `clr/...` or `codec/...`;
- **version**: the file's version;
- **sha256**: what the file must hash to; nothing that doesn't is used;
- **min-pogue**: the oldest wine-pogue release number (the N of `-pogueN`) the line is for; 0 for any;
- **source**: an `https://` address, tried in order. `<address>#<member>` is a file inside a ZIP there.

The file itself explains each field in more detail.

### Your own mirror

To serve the files from a machine of your own (for a LAN of computers without the internet, say):

1. Put the files on an HTTPS server.
2. Make a copy of `downloads.txt` with your addresses added as the first source on each line (keep the checksums as they are: a mirror must serve the identical files).
3. Point wine-pogue at it:

   ```bash
   export WINE_POGUE_DOWNLOADS_URL=https://mirror.example.lan/downloads.txt
   ```

The address must start with `https://`. A file from your mirror that doesn't match its checksum isn't used.

# Building

How to build wine-pogue from source, make runners from your build, and change its patches. You only need this to work on wine-pogue itself: players can use the [releases](https://github.com/geoffwoollams/wine-pogue/releases), or [Pogue](https://github.com/geoffwoollams/pogue).

## What you need

- x86-64 Linux with **Docker** (everything is compiled inside Ubuntu 22.04 and Debian containers, so your distribution's compilers don't matter, and the result runs on glibc 2.35 or newer), and `git`, `rsync`, `curl` and `python3`.
- **GE-Proton**, at the version `GE_PROTON_VERSION` in `scripts/common.sh` names. vkd3d-proton's `d3d12.dll` and `d3d12core.dll`, and the `wintypes.dll` and `windows.storage.dll` the runners ship, are copied from it, unmodified. The scripts look for it in Steam's `compatibilitytools.d` folders (`~/.local/share/Steam/compatibilitytools.d`, `~/.steam/root/compatibilitytools.d`, the Flatpak Steam's) and in Lutris's Proton runners, or set `GE_PROTON=/path/to/GE-Proton<version>`.
- Plenty of disk space and time: the first build compiles Wine for x86-64, i386 and ARM, FFmpeg and the ARM JIT.

## Getting the source

```bash
git clone https://github.com/geoffwoollams/wine-pogue.git
cd wine-pogue
```

Everything the scripts fetch or build goes in `build/`, which git ignores.

## Building

```bash
scripts/build-dxvk.sh          # DXVK with patches/dxvk/, 64-bit and 32-bit: build/dxvk, build/dxvk32
scripts/build-wine.sh -j 16    # Wine with patches/wine/, installed into build/wine-root
build/wine-root/usr/local/bin/wine --version
```

`scripts/build-wine.sh`:

- clones Wine at `WINE_TAG` (from `scripts/common.sh`) into `build/src/wine`;
- applies every patch in `patches/wine/`, in order, to a copy of the tag (`build/src/wine-patched`), and copies only the files that differ into `build/src/wine`, so `make` rebuilds only what changed;
- builds FFmpeg and dav1d (`scripts/build-ffmpeg.sh`) and the ARM JIT (`scripts/build-dynarmic.sh`) the first time, or when their versions change;
- configures and builds Wine in the `docker/Dockerfile.wine` container, and installs it into `build/wine-root`;
- adds Electron (`ELECTRON_VERSION`, checked against its pinned checksum), which shows the web pages in apps.

Its version comes out as `wine-<WINE_TAG without wine->-pogue<POGUE_VERSION>`, for example `wine-12.0-rc2-pogue18`.

Run `scripts/build-dxvk.sh` again when `DXVK_COMMIT` or `patches/dxvk/` changes. vkd3d-proton isn't built here: it comes from GE-Proton as above.

### For ARM64 (aarch64) Linux

```bash
scripts/build-wine-arm64.sh    # after scripts/build-wine.sh: installed into build/arm64/wine-root
```

It cross-compiles on an x86-64 computer, from the same patched source, and builds DXVK, OpenAL Soft, FFmpeg and the ARM JIT for aarch64 when they're missing or their versions changed. Unpack two things by hand first: llvm-mingw into `build/arm64/llvm-mingw`, and GE-Proton's aarch64 build (`GE_ARM64_VERSION` in `scripts/common.sh`) into `build/arm64/ge`.

After changing `patches/dxvk/` or `patches/openal/`, run `scripts/build-dxvk.sh --arm64` or `scripts/build-openal.sh --arm64` yourself.

### Web pages

`scripts/test-web.sh` runs the web tests on your build, on a virtual display. `scripts/update-electron.sh --check` says whether there is a newer supported Electron, and `scripts/update-electron.sh latest` changes to it once the web tests pass with it.

### DOSBox-X

```bash
scripts/build-dosbox-x.sh
```

Builds wine-pogue's own DOSBox-X (`DOSBOX_X_COMMIT`, with `patches/dosbox-x/`) in a container: DOSBox-X with SDL2, FluidSynth and SDL_net built in, its shaders, the GeneralUser GS SoundFont and their licences. It writes `build/dosbox-x/` (the folder players get in `~/.local/share/wine-pogue/dosbox-x`) and `dist/wine-pogue-dosbox-x-x86_64.tar.xz`. To try your build, copy `build/dosbox-x/` over `~/.local/share/wine-pogue/dosbox-x/`.

## Making a runner

```bash
scripts/make-runner.sh ~/.local/share/lutris/runners/wine            # wine-<version>
scripts/make-runner.sh ~/runners wine-dev                            # with a folder name of your own
scripts/make-runner.sh --arm64 ~/runners                             # wine-<version>-aarch64, for ARM64 Linux
```

It stages the build as one runner folder: `bin/wine`, `lib/wine/<arch>-windows` with DXVK's and vkd3d-proton's DLLs in place of Wine's own, and `share/wine` with Electron and `share/wine/uwp` (`uwptool.py` and the `apps/` defaults). Any launcher can use it like a release (see [Other launchers](Other-launchers)).

[Pogue](https://github.com/geoffwoollams/pogue) can use your checkout directly: set `WINE_UWP_DIR` to it, or `custom_runtime` in `~/.config/pogue/settings.json`. Pogue makes a runner from your build with `scripts/make-runner.sh` and uses `scripts/uwptool.py` and `apps/` straight from the checkout.

For a quick test without a launcher:

```bash
scripts/test-run.sh ~/Games/UWP/Microsoft.MinecraftUWP
scripts/test-run.sh ~/Downloads/Game.msixbundle 60     # unpacked first; stopped after 60 seconds
```

`scripts/test-run.sh` stages the build as a runner in `build/runner/wine-dev` (again whenever the build, `uwptool.py` or `apps/` are newer) and starts the app the way launchers do, logging each run.

### The release archives

```bash
scripts/package-release.sh
```

Packs both builds into `dist/`, each with a `.sha256`: `wine-pogue-runner-x86_64.tar.xz` and `wine-pogue-runner-aarch64.tar.xz` (left out with `--no-arm64`), plus `dist/NOTES.md`. Each archive holds a `SOURCE.txt` saying where the source of every part comes from. It refuses to run with uncommitted changes in `patches/`, `docker/`, `scripts/` or `webengine/` (a runner's source must match a commit), and when a build's version isn't the one `scripts/common.sh` names or it wasn't made from the patches in `patches/wine/`.

## The repository

| Folder | What |
|---|---|
| `patches/wine/` | wine-pogue's changes to Wine: `NNNN-name.patch`, applied in order with `git apply` on `WINE_TAG` |
| `patches/dxvk/` | Changes to DXVK (the CoreWindow and composition swap chains Store apps draw into, ...) |
| `patches/dynarmic/` | Changes to dynarmic, the ARM JIT that runs phone and Windows RT apps' ARM code |
| `patches/dosbox-x/` | Changes to DOSBox-X (drawing into wine-pogue's window, ...) |
| `scripts/` | The build scripts, `common.sh` (every pinned version), `uwptool.py` (the runner's helper) and code generators |
| `webengine/` | The scripts Electron runs to show apps' web pages, and the web tests |
| `docker/` | The containers everything is built in |
| `apps/` | Settings for particular apps, which the runner carries: see [`apps/README.md`](https://github.com/geoffwoollams/wine-pogue/blob/main/apps/README.md) |
| `phone/` | wine-pogue's Windows Phone runtime (Silverlight and XNA apps) |
| `third_party/` | dynarmic and its parts, as built |
| `tests/` | Tests |
| `downloads.txt` | The copy of `downloads.txt` for releases before pogue17 (see [Offline machines](Offline-machines#downloadstxt)) |

## Changing Wine

Edit the source in `build/src/wine`, never `build/src/wine-patched`: that copy is the baseline, the tag with every patch, which `build-wine.sh` makes again on each run. Changes you make in `build/src/wine` are built as they are and never overwritten.

To turn a change into a patch:

1. Check the files you'll touch still match the baseline before you start (`cmp build/src/wine/<file> build/src/wine-patched/<file>`), so the patch holds only your change.
2. Give it the next free number: `ls patches/wine | tail -1`.
3. Start it with a `Subject: <dll>: <what it does>` line and a paragraph on why, then one diff per file against the baseline:

   ```bash
   f=dlls/twinapi.appcore/main.c
   { echo "diff --git a/$f b/$f"
     diff -u --label a/$f --label b/$f build/src/wine-patched/$f build/src/wine/$f; } >> patches/wine/NNNN-name.patch
   ```

   For a new file, use `new file mode 100644` and `/dev/null` as the old side.
4. Check it applies on the baseline (use absolute paths with `git -C`):

   ```bash
   git -C "$PWD/build/src/wine-patched" apply --check "$PWD/patches/wine/NNNN-name.patch"
   ```

5. Build again with `scripts/build-wine.sh`.

Fix an earlier patch in place only when the change belongs to it; otherwise add a new one.

## Downloads

Anything wine-pogue downloads on players' machines has a pinned address and SHA-256, listed in `downloads.txt` and built into `win16rt` (`programs/win16rt/main.c`) or `uwptool.py` (`FRAMEWORK_DOWNLOADS`, `CLR_DOWNLOADS`, `CODEC_DOWNLOADS`). `scripts/check-downloads.sh` downloads every source of every one again and compares its checksum; run it after changing any of them.

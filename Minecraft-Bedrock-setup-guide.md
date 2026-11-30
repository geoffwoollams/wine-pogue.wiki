# Minecraft Bedrock Guide

Using wine-uwp you can play the old <= 1.21 versions of Minecraft Bedrock on Linux.

**LAN play is supported!**

Easiest way to obtain old Minecraft versions is using Bedrock UWP Downloader (https://github.com/geoffwoollams/bedrock-uwp-downloader/releases) to download the .appx file for the version you are after.

## Easiest: UWP Launcher

[UWP Launcher](https://github.com/geoffwoollams/wine-uwp-gui) does all of the setup for you, with no terminal needed:

1. Download `wine-uwp-gui-x86_64` from the [UWP Launcher releases](https://github.com/geoffwoollams/wine-uwp-gui/releases), make it executable and run it:

        chmod +x ~/Downloads/wine-uwp-gui-x86_64 && ~/Downloads/wine-uwp-gui-x86_64

   It offers to add itself to your applications menu (under Games), then downloads and installs wine-uwp by itself.
2. **Drop the `.appx` file onto the UWP Launcher window.** It is unpacked and set up straight away; you can follow the progress in the panel at the bottom. (Once UWP Launcher is installed you can also just open the `.appx` from your file manager.)
3. Select Minecraft and press **Play**.

Want more than one version? Drop another version's `.appx` and choose **Keep both**: each version keeps its own worlds and settings.

## From a terminal

This example sets up and runs Minecraft Bedrock 1.21.114.01. Change the file name to match your `.appx` download.

    mkdir -p ~/Games && cd ~/Games
    git clone https://github.com/geoffwoollams/wine-uwp.git
    cd wine-uwp
    scripts/fetch-release.sh
    scripts/run-app.sh "$HOME/Downloads/Minecraft-UWP-1.21.114.1-x64.appx"

The first time, `run-app.sh` unpacks the `.Appx` (into `~/.local/share/wine-uwp/packages`) and sets it up, then starts it. After that, start it with:

    scripts/run-app.sh Microsoft.MinecraftUWP

To keep several versions side by side, each with its own worlds and settings, set each one up with a name for it, then switch between them:

    scripts/setup-prefix.sh "$HOME/Downloads/Minecraft-UWP-1.21.114.1-x64.appx" --data-slot 1.21.114.01
    scripts/setup-prefix.sh "$HOME/Downloads/Minecraft-UWP-1.19.83.1-x64.appx" --data-slot 1.19.83.1
    scripts/setup-prefix.sh --switch Microsoft.MinecraftUWP 1.21.114.01

# Minecraft Bedrock Guide

Using wine-uwp you can play the old <= 1.21 versions of Minecraft Bedrock on Linux.

**LAN play is supported!**

Easiest way to obtain old Minecraft versions is using BedrockDownloader (https://github.com/Riyoway/BedrockDownloader/releases) to download the .Appx file for the version you are after. Use the filter to limit to legacy UWP versions.

## Easiest: UWP Launcher

[UWP Launcher](https://github.com/geoffwoollams/wine-uwp-gui) does all of the setup for you, with no terminal needed:

1. Download `wine-uwp-gui-x86_64` from the [UWP Launcher releases](https://github.com/geoffwoollams/wine-uwp-gui/releases), make it executable and run it:

        chmod +x ~/Downloads/wine-uwp-gui-x86_64 && ~/Downloads/wine-uwp-gui-x86_64

   It offers to add itself to your applications menu (under Games), then downloads and installs wine-uwp by itself.
2. **Drop the `.Appx` file onto the UWP Launcher window.** It is unpacked and set up straight away; you can follow the progress in the panel at the bottom. (Once UWP Launcher is installed you can also just open the `.Appx` from your file manager.)
3. Select Minecraft and press **Play**.

Want more than one version? Drop another version's `.Appx` and choose **Keep both**: each version keeps its own worlds and settings, and you switch between them from the sidebar.

## From a terminal

This example sets up and runs Minecraft Bedrock 1.21.114.01. Change the file name to match your `.Appx` download.

    mkdir -p ~/Games && cd ~/Games
    git clone https://github.com/geoffwoollams/wine-uwp.git
    cd wine-uwp
    scripts/fetch-release.sh
    scripts/run-app.sh "$HOME/Downloads/Release 1.21.114.01.appx"

The first time, `run-app.sh` unpacks the `.Appx` (into `~/.local/share/wine-uwp/packages`) and sets it up, then starts it. After that, start it with:

    scripts/run-app.sh Microsoft.MinecraftUWP

To keep several versions side by side, each with its own worlds and settings, set each one up with a name for it, then switch between them:

    scripts/setup-prefix.sh "$HOME/Downloads/Release 1.21.114.01.appx" --data-slot 1.21.114.01
    scripts/setup-prefix.sh "$HOME/Downloads/Release 1.19.83.1.appx" --data-slot 1.19.83.1
    scripts/setup-prefix.sh --switch Microsoft.MinecraftUWP 1.21.114.01

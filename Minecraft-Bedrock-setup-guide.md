# Minecraft Bedrock Guide

Using wine-uwp you can play the old <= 1.21 versions of Minecraft Bedrock on Linux.

Easiest way to obtain old Minecraft versions is using BedrockDownloader (https://github.com/Riyoway/BedrockDownloader/releases) to download the .Appx file for the version you are after. Use the filter to limit to legacy UWP versions.

This example will setup and run Minecraft Bedrock 1.21.114.01. Change version numbers and folders as required to match your .Appx download.

    mkdir ~/Games
    cd ~/Games
    git clone https://github.com/geoffwoollams/wine-uwp.git
    cd wine-uwp/
    scripts/fetch-release.sh
    unzip "$HOME/Downloads/Release 1.21.114.01.appx" -d ~/Games/Minecraft-1.21.114.01
    wget -P ~/Downloads "https://raw.githubusercontent.com/M1k3G0/Win10_LTSC_VP9_Installer/master/Microsoft.VCLibs.140.00_14.0.33519.0_x64__8wekyb3d8bbwe.Appx"
    mkdir -p ~/.local/share/wine-uwp/frameworks/Microsoft.VCLibs.140.00_14.0.33519.0_x64__8wekyb3d8bbwe
    unzip "$HOME/Downloads/Microsoft.VCLibs.140.00_14.0.33519.0_x64__8wekyb3d8bbwe.Appx" -d ~/.local/share/wine-uwp/frameworks/Microsoft.VCLibs.140.00_14.0.33519.0_x64__8wekyb3d8bbwe
    scripts/setup-prefix.sh ~/Games/Minecraft-1.21.114.01/
    scripts/run-app.sh Microsoft.MinecraftUWP


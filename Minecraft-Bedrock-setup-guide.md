# Minecraft Bedrock Guide

Using wine-uwp you can play the old <= 1.21 versions of Minecraft Bedrock on Linux.

**LAN play is supported!**

Easiest way to obtain old Minecraft versions is using BedrockDownloader (https://github.com/Riyoway/BedrockDownloader/releases) to download the .Appx file for the version you are after. Use the filter to limit to legacy UWP versions.

This example will setup and run Minecraft Bedrock 1.21.114.01. Change version numbers and folders as required to match your .Appx download.

    mkdir ~/Games
    cd ~/Games
    git clone https://github.com/geoffwoollams/wine-uwp.git
    cd wine-uwp/
    scripts/fetch-release.sh
    unzip "$HOME/Downloads/Release 1.21.114.01.appx" -d ~/Games/Minecraft-1.21.114.01
    scripts/setup-prefix.sh ~/Games/Minecraft-1.21.114.01/
    scripts/run-app.sh Microsoft.MinecraftUWP


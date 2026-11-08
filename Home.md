# Welcome to the VirtualBox VNC Windows wiki!

This is the wiki for the **VirtualBox VNC Windows** repository. It provides a step-by-step guide on how to compile your own version of **VirtualBox for Windows with VNC support**, using Microsoft Visual Studio 2022, KMK and PowerShell.

## Getting started

The guides are meant to be followed in order:

1. [Build Environment Setup](Build-Environment-Setup): install and configure the required tools (Visual Studio, Windows SDK/WDK, Python, Qt, Yasm/NASM).
2. [Build Configuration Examples](Build-Configuration-Examples): example `LocalConfig.kmk` files and build options.
3. [Building libvncserver](Building-libvncserver): compile the LibVNCServer dependency.
4. [Building from Source](Building-VirtualBox): apply the source modifications and compile VirtualBox with KMK.
5. [Common Issues](Common-Issues): known problems and workarounds.

## What you will need

- A Windows machine with enough disk space and RAM for a full VirtualBox build.
- Microsoft Visual Studio 2022 with the C++ components, plus the Windows SDK and WDK.
- The VirtualBox source tree and the LibVNCServer sources.

## Need help?

If you run into a problem, check [Common Issues](Common-Issues) first. If your problem is not listed, open an issue in the repository and include your toolchain versions and the relevant part of the build log.

## Disclaimer

This project is provided as is, without any warranty. VirtualBox is a trademark of Oracle and its affiliates. Do not distribute your private code-signing certificate or private key.
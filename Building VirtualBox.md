# Building from Source

This guide explains how to compile the custom VNC-enabled VirtualBox build on Windows using **Microsoft Visual Studio 2022**, **KMK**, and PowerShell.

Before starting, make sure you have completed the steps described in:
- [Requirements & Installation](Requirements-and-Installation)
- [Build Configuration Examples](Build-Configuration-Examples)
- [Building libvncserver](Building-libvncserver), if required by your configuration.

## 1. Prepare the build environment

Make sure the required build tools and dependencies are installed and configured.

In particular, verify that:
- Visual Studio 2022 and the required C++ components are installed.
- The Windows SDK and WDK are available.
- Python, Qt, Yasm/NASM, and the other required tools are configured.
- The `LocalConfig.kmk` file contains the correct paths and build options.
- The libvncserver dependency is available if required by your source configuration.

It is recommended to start PowerShell from the **Visual Studio 2022 x64 Native Tools environment**, so that the appropriate MSVC compiler and linker tools are available.

## 2. Configure PowerShell environment variables

Set the kBuild directory and add its executable directory to the `PATH` environment variable.

Example:

```powershell
$env:KBUILD_PATH = "C:\Dev\virtualbox\kBuild\kBuild"

$env:PATH = "C:\Dev\virtualbox\kBuild\kBuild\bin\win.amd64;" + $env:PATH
```

Adjust these paths to match your local source tree and kBuild installation.

You can verify that KMK is accessible with:

```powershell
Get-Command kmk.exe
```

## 3. Navigate to the VirtualBox source directory

Change the current directory to the root of your VirtualBox source tree.

```powershell
cd C:\Dev\virtualbox
```

Make sure you are running the command from the correct source directory.

## 4. Start the compilation

Run KMK using the following command:

```powershell
kmk.exe -k -j 8
```

This starts the VirtualBox build with up to eight parallel jobs.

### KMK command-line options

| Option | Description |
|---|---|
| `-k` | Continue building other targets when an error occurs, where possible. |
| `-j 8` | Run up to eight build jobs in parallel. |

### Adjusting the number of parallel jobs

The number after `-j` can be changed according to your system's available CPU and memory resources.

For example, to use 12 parallel jobs:

```powershell
kmk.exe -k -j 12
```

You can increase or decrease this value depending on your hardware and available memory.

**Note:** The `-j` value specifies the number of parallel build jobs, not the number of physical CPU cores. Using more jobs can improve compilation speed, but also increases CPU and memory usage.

## 5. Check the build result

Wait for KMK to finish compiling the requested targets.

If the build completes successfully, the generated binaries and installation packages will be available in the corresponding build output directories.

If compilation fails, review the error messages in the PowerShell output and check the relevant configuration, dependencies, and toolchain versions.

For known problems and possible workarounds, see [Common Issues](Common_Issues).

## Additional notes

- The environment variables configured with `$env:` apply only to the current PowerShell session.
- If you open a new PowerShell window, you must configure them again.
- Do not distribute your private code-signing certificate or private key.
- This is an unofficial custom build of VirtualBox and is not supported or endorsed by Oracle.
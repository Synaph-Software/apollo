# Install and maintain Apollo

Use an x64 PC running Windows 11. You need a usable microphone for live input and a Windows audio output for monitoring. Apollo works locally. An internet connection is needed to check GitHub or download a different release.

Download ApolloSetup.exe from the official Synaph-Software/apollo release. For the archive, extract all files before opening the installer. Compare the file's SHA-256 value with SHA256SUMS.txt from the same release. A checksum alone cannot establish the publisher's identity. This build has no Windows publisher signature. Leave Windows security features enabled.

Choose Just me for %LocalAppData%\Programs\Synaph\Apollo or Everyone for %ProgramFiles%\Synaph\Apollo. Choose a local application folder and a Start menu shortcut. An existing installation keeps its location. Close active recordings and let file work finish before replacing files.

## Version history

Setup verifies the release list online. When offline, use the included version or an available verified cached copy. Search Version history by release number, date or note. Selecting a compatible older version pins it. In Settings, open Version history and select the installed version to resume automatic upgrades. Repair replaces damaged application files. Back up your library in Settings before changing versions.

## Updates

In Settings → Updates, choose Manual, Notify me or Automatic. Manual checks only on request. Notify me is the default. It checks GitHub after launch and every six hours while running. Automatic adds a timing choice. Choose the next launch, five minutes of inactivity or as soon as the package is ready. Recordings and pending file operations delay installation.

Select Check for updates. When Apollo finds a compatible release, the button changes to Update. Select What's new for notes. Update authorizes a restart and briefly pauses audio. Windows may request permission for an all-users installation.

The three-dot menu contains Version history, Repair Apollo when available, Update logs and Clear update cache. To pause automatic upgrades, select the installed release in Version history and turn on Stay on this version. Clearing the cache leaves the library intact.

Only As soon as available offers Allow Apollo to restart while in use. It starts off. When idle always waits for inactivity. Recordings and protected work always delay restarts.

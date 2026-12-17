# BuildRoyalePS

A fan-made private server for Build Royale, as an app of its own for Windows, Mac and Chromebook. Play against bots that build and fight back, or make a party and play together with a code.

## Download

**[Get the newest version](https://github.com/IslandRoyaleHolder/buildroyaleps/releases/latest)**, then pick the file for your computer:

| Computer | File |
| --- | --- |
| Windows 10 or 11 | `BuildRoyalePS-Setup-….exe` |
| Mac with an Apple chip (M1, M2, M3, M4) | `BuildRoyalePS-…-Mac-Apple-chip.dmg` |
| Mac with an Intel chip | `BuildRoyalePS-…-Mac-Intel.dmg` |
| Chromebook | `BuildRoyalePS-…-Chromebook-Linux-x64.deb` (ARM Chromebooks: `…-Chromebook-Linux-ARM.deb`) |
| Other Linux | the `.deb`, or `BuildRoyalePS-…-Linux-x64.AppImage` |

The Mac and Chromebook files show up a few minutes after each new version. Everybody plays together, whatever computer they use, as long as they have the same version. You need the internet: the app loads the game's pictures and sounds from the game's own site.

### Windows

Open the file. Windows may say "Windows protected your PC", because the app is not signed by a big company: press More info, then Run anyway, only if you downloaded it from this page. The app updates itself.

### Mac

1. Open the `.dmg` and drag BuildRoyalePS into Applications. About This Mac, in the Apple menu, tells you if your Mac has an Apple chip or an Intel one.
2. The first time, the Mac says it could not check the app, because it is made by fans and not signed with Apple. Press Done, then go to System Settings, Privacy & Security, and press Open Anyway next to BuildRoyalePS. Only do this if you got it from this page.
3. If it says the app is damaged, open Terminal, paste `xattr -cr /Applications/BuildRoyalePS.app`, press Return and open the app again.

When there is a new version the app tells you, and its button brings you to the download page.

### Chromebook

1. Turn on Linux, once: Settings, About ChromeOS, Developers, Linux development environment, Set up. School and work Chromebooks may not allow it.
2. Download the `.deb`, open the Files app and double-click it in Downloads. Press Install.
3. Open BuildRoyalePS from the launcher, in the Linux apps folder.

When there is a new version the app tells you; install the new `.deb` the same way.

## Your progress

Signing in with Google is optional. It keeps your progress in your own Google Drive and gives you a player ID. [How your data is handled](https://island-royale.onrender.com/private-server/privacy)

## Good to know

This is a fan project. It is not made by, approved by or connected with the makers of Build Royale. The game, its name and its art belong to them. The app shows the game's pictures and sounds from their own website, and what you earn here stays here: it never becomes part of your real account.

The Mac and Linux files are made on GitHub from the app inside the Windows installer (see `.github/workflows`), so every computer runs the same app.

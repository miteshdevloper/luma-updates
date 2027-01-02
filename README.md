# Luma Update · LJ Studio

Stable updates for installed Luma OS 1.0 amd64 only. This package replaces the original Luma app suite. It does not install an operating system or change partitions.

## 1.0.1 — Connectivity

- Open **Luma Wi-Fi** or use the arrow beside Wi-Fi in Control Center to see nearby networks, signal strength and saved connections. NetworkManager handles credentials.
- Open **Luma Update** from Search or the Store to check for signed desktop releases. Review the version before approving with your administrator password. Checks are manual. Debian packages and Flatpaks keep their own update tools.

## 1.0.2 — Desktop Controls

- **Default apps** in Luma Home: choose the app that opens web links, email links, folders, text files, Photos, Video, Music, PDFs, Word documents, spreadsheets and presentations. Each choice is written to the XDG defaults and read back to confirm it.
- **Tap Windows to open the launcher:** tapping the Windows/Super key by itself opens the application menu. Windows + E, Windows + S and the other Super shortcuts still work. Existing accounts get the binding once at sign-in.
- **Keyword search:** Search now finds Default Apps, Taskbar and Touchpad by names such as browser, mail, dock, panel, gestures, trackpad and natural scrolling.
- **Taskbar page:** move the top bar between the top and bottom of the screen, change top-bar size and icon size, choose auto-hide behaviour, pick a clock format, and resize or hide the dock.
- **Touchpad and gestures:** enable or disable the touchpad, tap to click, natural scrolling, disable-while-typing and the scroll method. Three- and four-finger swipes can switch workspaces, open Window Overview or show the desktop. A bundled helper applies the settings and reads swipe gestures directly from the touchpad.

## One-time installation

Download [luma-desktop_1.0.2_amd64.deb](https://miteshdevloper.github.io/luma-updates/luma-desktop_1.0.2_amd64.deb) in Firefox or copy it from another computer using a data drive. Open a terminal in the folder containing the file. Compare the SHA-256 below with the release announcement from LJ Studio before installing.

```sh
echo 'f29310235ef93339f686ff18ac9a2c05d9a16a9337334c22096d59d2cf3fe7ed  luma-desktop_1.0.2_amd64.deb' | sha256sum -c - && sudo apt install ./luma-desktop_1.0.2_amd64.deb
```

If verification fails, stop. Sign out and back in after installation. The package includes the public archive key and configures APT to use the stable channel. The first download relies on your independent checksum check; subsequent updates use signed APT metadata.

Archive signing fingerprint: `F3B9 E990 E4C3 66BF 5283 6206 46B2 E06B F977 D8FA`.

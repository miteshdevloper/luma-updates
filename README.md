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

## 1.0.3 — Luma Office

- **Luma apps in as defaults:** at sign-in, Luma Notes, Files, Photos, Media, Reader, Writer, Sheets and Slides become the default handlers for their document types. A choice you already made yourself is kept. Browser and email stay untouched because Luma has no equivalent yet.
- **Writer outline:** a new outline button lists every Title and Heading in the document. Click a section to jump the caret straight to it; the list follows your edits.
- **Sheets formulas:** new COUNTIF, SUMIF, AVERAGEIF, COUNTBLANK, LARGE, SMALL, AND, OR, NOT, SIGN, ROUNDUP, ROUNDDOWN, TRUNC, CEILING, FLOOR, STDEV, STDEVP, VAR and VARP. Criteria ranges use the calculated value of formula cells, and broken cells are skipped.
- **Slides:** eight themes with four new ones (Ember, Lagoon, Orchid, Graphite). Bodies understand Markdown-style formatting - `-` for bullets, `**bold**`, `*italic*`, `__underline__` and `` `code` `` - in thumbnails, Present mode and PDF export. Present mode adds a gentle fade between slides, skipped when Reduce motion is on.

## One-time installation

Download [luma-desktop_1.0.3_amd64.deb](https://miteshdevloper.github.io/luma-updates/luma-desktop_1.0.3_amd64.deb) in Firefox or copy it from another computer using a data drive. Open a terminal in the folder containing the file. Compare the SHA-256 below with the release announcement from LJ Studio before installing.

```sh
echo '4c62e6dbbffba3dca5e5ffd62e3dfe918682b57d027894c8575a8a8113e36471  luma-desktop_1.0.3_amd64.deb' | sha256sum -c - && sudo apt install ./luma-desktop_1.0.3_amd64.deb
```

If verification fails, stop. Sign out and back in after installation. The package includes the public archive key and configures APT to use the stable channel. The first download relies on your independent checksum check; subsequent updates use signed APT metadata.

Archive signing fingerprint: `F3B9 E990 E4C3 66BF 5283 6206 46B2 E06B F977 D8FA`.

## 1.0.4

Luma 1.0.4 — reliability, recovery, Office depth, security updates, utilities, and performance improvements.

SHA-256: d27129c99b5ec903f17bf06b4c33ddcbf14cdd4ef4d1b1080df2d7e6a274c977

## 1.0.5

Luma 1.0.5 — fix desktop widgets disappearing during XFCE startup.

SHA-256: eaa347cc1f879965edf84a3b6b31359d71a60b2671af9fe4967cda58e058f0e3

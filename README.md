# Luma Update · LJ Studio

Stable updates for installed Luma OS 1.0 amd64 only. This package replaces the original Luma app suite. It does not install an operating system or change partitions.

## 1.0.1 — Connectivity

- Open **Luma Wi-Fi** or use the arrow beside Wi-Fi in Control Center to see nearby networks, signal strength and saved connections. NetworkManager handles credentials.
- Open **Luma Update** from Search or the Store to check for signed desktop releases. Review the version before approving with your administrator password. Checks are manual. Debian packages and Flatpaks keep their own update tools.

## One-time installation

Download [luma-desktop_1.0.1_amd64.deb](https://miteshdevloper.github.io/luma-updates/luma-desktop_1.0.1_amd64.deb) in Firefox or copy it from another computer using a data drive. Open a terminal in the folder containing the file. Compare the SHA-256 below with the release announcement from LJ Studio before installing.

```sh
echo 'dbbf5c500f592710f76e07ec004be05cf90eb39b98959a1a1c957dcd03b58eeb  luma-desktop_1.0.1_amd64.deb' | sha256sum -c - && sudo apt install ./luma-desktop_1.0.1_amd64.deb
```

If verification fails, stop. Sign out and back in after installation. The package includes the public archive key and configures APT to use the stable channel. The first download relies on your independent checksum check; subsequent updates use signed APT metadata.

Archive signing fingerprint: `F3B9 E990 E4C3 66BF 5283 6206 46B2 E06B F977 D8FA`.

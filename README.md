# FERN-Downloads

Öffentliche Testversionen (Alpha) von **FERN** für Android TV und Fire TV.
FERN ist eine mit der Fernbedienung bedienbare App für Serien, Filme und
Live-TV. Der Quellcode der App liegt in einem privaten Repository. Hier liegen
nur die installierbaren APKs, ihre Prüfsummen, die LGPL-Quellarchive und der
Update-Feed.

**Aktuelle Version: 0.11.1 Alpha** (Versionscode 32, 22.12.2026) ·
[Was ist neu?](CHANGELOG.md)

## Erstinstallation

Öffne den [direkten APK-Link](https://github.com/MEINJJU/FERN-Downloads/releases/download/v0.11.1-alpha/FERN-0.11.1-alpha.apk)
in der App *Downloader* auf dem Fire TV. Bei einer vorhandenen
FERN-Installation installierst du 0.11.1 Alpha als Update. Profile, Fortschritt
und Einstellungen bleiben erhalten.

[Release und Prüfsumme](https://github.com/MEINJJU/FERN-Downloads/releases/tag/v0.11.1-alpha)
· [Alle Versionen](https://github.com/MEINJJU/FERN-Downloads/releases)

## Updates

Ab Version 0.4.2 findet FERN neue Versionen selbst: **Einstellungen → Nach
Updates suchen**. Die App liest dafür [`update.json`](update.json) aus diesem
Repository, lädt die APK von GitHub, prüft die SHA-256-Prüfsumme und öffnet
den Android-Installationsdialog. Ältere Versionen (vor 0.4.2) einmalig über
den Link oben aktualisieren.

## Inhalt dieses Repositorys

| Datei / Ort | Zweck |
| --- | --- |
| `update.json` | Update-Feed der App: neueste Version, APK-URL, SHA-256 |
| [Releases](https://github.com/MEINJJU/FERN-Downloads/releases) | APK, `.sha256`, Quellarchive für FFmpeg/DTS und LibVLC (LGPL) |
| [CHANGELOG.md](CHANGELOG.md) | Änderungen je Version |
| [CLAUDE.md](CLAUDE.md) | Hinweise zur Pflege dieses Repositorys |

## Lizenzen

FERN enthält FFmpeg (DTS-Decoder) und LibVLC unter der LGPL 2.1 oder neuer
sowie AndroidX Media3 unter Apache 2.0. Die zugehörigen Quellarchive liegen
jedem Release ab 0.5.2 bei. Lizenztexte stecken in der APK unter
`assets/licenses`.

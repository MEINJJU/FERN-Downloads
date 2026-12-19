# CLAUDE.md – FERN-Downloads

Dieses **öffentliche** Repository verteilt die FERN-App. Es enthält keinen
Quellcode. Die App selbst liegt im privaten Repository `MEINJJU/FERN`. Dort
stehen in `README.md`, `CHANGELOG.md` und `CLAUDE.md` Architektur, Stand und
der vollständige Release-Ablauf.

Mit dem Nutzer Deutsch sprechen. Commits auf Englisch
(`chore: publish FERN X.Y.Z alpha update`, `docs: …`).

## Was hier liegt

- `update.json`: Update-Feed, den die App unter
  `https://raw.githubusercontent.com/MEINJJU/FERN-Downloads/main/update.json`
  liest. Max. 16 KiB.
- `README.md`: Erstinstallation für Nutzer (Link auf die aktuelle APK).
- `CHANGELOG.md`: nutzerfreundliche Änderungen je Version.
- GitHub Releases (nicht in Git): Pre-Release je Version mit Tag
  `v<versionName>` und den Assets `FERN-<versionName>.apk`,
  `FERN-<versionName>.apk.sha256`, `FERN-<versionName>-DTS-Quellen.tar.xz`,
  `FERN-<versionName>-LibVLC-Quellen.tar.gz`.

## update.json – Format und Regeln

```json
{
  "versionCode": 25,
  "versionName": "0.6.9-alpha",
  "apkUrl": "https://github.com/MEINJJU/FERN-Downloads/releases/download/v0.6.9-alpha/FERN-0.6.9-alpha.apk",
  "sha256": "<64 Hex-Zeichen>"
}
```

Die App lehnt den Feed ab, wenn eine dieser Regeln verletzt ist:

- `apkUrl` ist exakt
  `https://github.com/MEINJJU/FERN-Downloads/releases/download/v<versionName>/FERN-<…>.apk`
  (HTTPS, Port 443, kein Query/Fragment).
- `versionName` passt auf `[0-9][A-Za-z0-9.+-]{0,39}`.
- `sha256` hat 64 Hex-Zeichen und stimmt mit der APK überein.
- `versionCode` ist größer als der installierte Code, sonst wird kein Update
  angeboten. Die APK darf höchstens 128 MiB groß sein.

## Neue Version veröffentlichen

1. Release mit allen vier Assets anlegen (APK wird im privaten Repo gebaut und
   signiert, nie hier).
2. `update.json` anpassen und die Prüfsumme gegen die `.sha256`-Datei des
   Releases prüfen.
3. Neuen Eintrag oben in `CHANGELOG.md` ergänzen. In `README.md` Versionsnummer
   und Erstinstallationslink anpassen.
4. Keine privaten Informationen veröffentlichen: keine Server-Adressen,
   Zugangsdaten, Diagnosedaten oder internen Prüfprotokolle.

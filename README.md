# BackupWerk Agent Updates

Dieses Repository enthält ausschließlich Release-Binaries für das automatische Agent-Update.

**Kein Quellcode** — der Source Code befindet sich im Hauptrepository `satitec/backupwerk`.

## Verfügbare Plattformen

| Asset | Plattform |
|-------|-----------|
| `backupwerk-agent-windows-amd64.exe` | Windows x64 |
| `backupwerk-agent-linux-amd64` | Linux x64 |
| `backupwerk-agent-linux-arm64` | Linux ARM64 |

## Funktionsweise

Der BackupWerk Agent prüft alle 6 Stunden dieses Repository auf neue Releases.
Bei einem verfügbaren Update wird die passende Binary heruntergeladen und der Agent automatisch aktualisiert.

## Sicherheit

- Dieses Repo benötigt einen Fine-Grained PAT mit ausschließlich `contents:read` Berechtigung
- Agents beim Kunden haben keinen Zugriff auf den Quellcode
- Downloads sind auf max. 100 MB begrenzt, Minimum 1 MB (Schutz gegen manipulierte Releases)
- Draft- und Pre-Releases werden automatisch ignoriert

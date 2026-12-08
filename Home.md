# Solarmanager Wiki

Energiemanagementsystem zur intelligenten Steuerung von PV-Anlagen, Wallboxen, Batteriespeichern und Fahrzeugladung.

## Installation

Es gibt drei Installationswege:

| Variante | Beschreibung |
|----------|-------------|
| **[Installation mit Docker](Installation-Docker)** | MariaDB nativ, Backend + Caddy + Portainer in Docker |
| **[Native Installation](Installation-Nativ)** | Alles direkt auf dem System (Apache, .NET, MariaDB) |
| **[Installation auf TrueNAS](Installation-TrueNAS)** | Als Custom App auf TrueNAS SCALE: MariaDB, Backend und Caddy in Docker |

### Schnellstart (Docker)

```bash
wget https://raw.githubusercontent.com/BBessler/Solarmanager/main/install/setup_docker.sh
chmod +x setup_docker.sh
./setup_docker.sh
```

## Weitere Themen

- **[Unterstützte Geräte](Unterstützte-Geräte)** — Alle kompatiblen Geräte mit Einrichtungshinweisen
- **[Backup & Restore](Backup-Restore)** — Datenbank sichern und wiederherstellen
- **[Update Docker](Update-Docker)** — Docker-Installation aktualisieren
- **[Status prüfen (Docker)](Status-Docker)** — Läuft der Solarmanager? Logs, Update-Ergebnis, Version
- **[Fehlerbehebung (Docker)](Fehlerbehebung-Docker)** — Docker startet nicht, Container startet immer neu, Oberfläche nicht erreichbar
- **[Update Nativ](Update-Nativ)** — Native Installation aktualisieren
- **[Status prüfen (Nativ)](Status-Nativ)** — Läuft der Solarmanager? Logs, Update-Ergebnis, Version
- **[Fehlerbehebung (Nativ)](Fehlerbehebung-Nativ)** — Dienst startet nicht, Oberfläche nicht erreichbar, Update hängt

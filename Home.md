# Solarmanager Wiki

Energiemanagementsystem zur intelligenten Steuerung von PV-Anlagen, Wallboxen, Batteriespeichern und Fahrzeugladung.

## Installation

Es gibt zwei Installationswege:

| Variante | Beschreibung | Empfehlung |
|----------|-------------|------------|
| **[Installation mit Docker](Installation-Docker)** | MariaDB nativ, Backend + Caddy + Portainer in Docker | **Empfohlen** |
| **[Native Installation](Installation-Nativ)** | Alles direkt auf dem System (Apache, .NET, MariaDB) | Für Fortgeschrittene |

### Schnellstart (Docker)

```bash
wget https://raw.githubusercontent.com/BBessler/Solarmanager/main/install/setup_docker.sh
chmod +x setup_docker.sh
./setup_docker.sh
```

## Weitere Themen

- **[Backup & Restore](Backup-Restore)** — Datenbank sichern und wiederherstellen
- **[Update Docker](Update-Docker)** — Docker-Installation aktualisieren
- **[Update Nativ](Update-Nativ)** — Native Installation aktualisieren

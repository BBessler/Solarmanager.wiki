# Update (Docker)

## Manuelles Update

```bash
wget -O update_docker.sh https://raw.githubusercontent.com/BBessler/Solarmanager/main/install/update_docker.sh
chmod +x update_docker.sh
./update_docker.sh
```

Das Script:
1. Prüft auf neue Versionen (Backend und Frontend)
2. Zeigt installierte vs. verfügbare Version an
3. Fragt nach Bestätigung
4. Lädt die neuen Releases herunter
5. Startet die Container neu
6. Wartet auf den Health-Check

## Automatisches Update (ohne Nachfrage)

```bash
./update_docker.sh --auto
```

## Beta-Versionen installieren

```bash
./update_docker.sh --beta
```

## Bestimmte Version installieren

```bash
./update_docker.sh --backend-version=backend-2026.12.01 --frontend-version=frontend-2026.12.01
```

## Update innerhalb des Containers

Falls das Update aus der Solarmanager-Oberfläche heraus angestoßen wird, läuft `update_container.sh` innerhalb des Docker-Containers. Dieses Script:
- Aktualisiert die Dateien in `/app`
- Gibt die Dateien danach wieder dem Besitzer von `~/solarmanager/app` zurück, damit `update_docker.sh` sie später überschreiben kann
- Beendet den Prozess mit `kill -TERM 1`
- Docker startet den Container durch die `restart: unless-stopped` Policy automatisch neu

Wie das Update ausgegangen ist, zeigt [Status prüfen (Docker)](Status-Docker#3-wie-ist-das-letzte-update-ausgegangen).

## docker-compose.yml fehlt

Das Update bricht dann mit `docker-compose.yml nicht gefunden` ab. Zwei Wege:

### Nur die Datei nachladen

Wenn `.env` und `Caddyfile` in `~/solarmanager` noch vorhanden sind:

```bash
cd ~/solarmanager
curl -fsSL https://raw.githubusercontent.com/BBessler/Solarmanager/main/docker/docker-compose.yml -o docker-compose.yml
docker compose up -d
```

Ohne SSL (Installation mit „SSL deaktiviert“) vorher die Zeile `"443:443"` aus der Datei entfernen:

```bash
sed -i '/"443:443"/d' docker-compose.yml
```

### Setup erneut ausführen

Wenn mehr fehlt (`.env`, `Caddyfile`, `Dockerfile`), einfach das Setup noch einmal laufen lassen:

```bash
wget -O setup_docker.sh https://raw.githubusercontent.com/BBessler/Solarmanager/main/install/setup_docker.sh
chmod +x setup_docker.sh
./setup_docker.sh
```

Das ist gefahrlos, die Daten bleiben erhalten:

- MariaDB läuft auf dem Host, die Datenbank wird nicht angefasst.
- Der Ordner `app/` wird nur überschrieben, `app/backups` (Sicherungen) bleibt.
- **Dasselbe DB-Passwort eingeben wie bei der ersten Installation.** Sonst ändert das Setup das Passwort des MariaDB-Benutzers `pi` auf das neue.
- `.env`, `Caddyfile` und das Portainer-Passwort werden neu gesetzt, die SSL-Art wird erneut abgefragt.
- Installiert wird die neueste Stable-Version. Eine Beta danach über die Oberfläche neu wählen.

## Versionen prüfen

```bash
cat ~/solarmanager/app/.solarmanager_versions
# Ausgabe:
# INSTALLED_BACKEND="backend-2026.12.01"
# INSTALLED_FRONTEND="frontend-2026.12.01"
```

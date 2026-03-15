# Updates

Der Solarmanager kann über Update-Scripts aktualisiert werden. Es gibt je nach Installationsart unterschiedliche Scripts.

## Docker-Installation

### Manuelles Update (vom Host)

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

### Automatisches Update (ohne Nachfrage)

```bash
./update_docker.sh --auto
```

### Beta-Versionen installieren

```bash
./update_docker.sh --beta
```

### Bestimmte Version installieren

```bash
./update_docker.sh --backend-version=backend-v1.2.3 --frontend-version=frontend-v1.2.3
```

### Update innerhalb des Containers

Falls das Update aus der Solarmanager-Oberfläche heraus angestoßen wird, läuft `update_container.sh` innerhalb des Docker-Containers. Dieses Script:
- Aktualisiert die Dateien in `/app`
- Beendet den Prozess mit `kill -TERM 1`
- Docker startet den Container durch die `restart: unless-stopped` Policy automatisch neu

## Native Installation

### Manuelles Update

```bash
wget -O update_solarmanager.sh https://raw.githubusercontent.com/BBessler/Solarmanager/main/install/update_solarmanager.sh
chmod +x update_solarmanager.sh
./update_solarmanager.sh
```

### Automatisches Update (ohne Nachfrage)

```bash
./update_solarmanager.sh --auto
```

### Beta-Versionen

```bash
./update_solarmanager.sh --beta
```

### Bestimmte Version

```bash
./update_solarmanager.sh --backend-version=backend-v1.2.3 --frontend-version=frontend-v1.2.3
```

## Versionen prüfen

Die aktuell installierten Versionen werden in einer Datei gespeichert:

- **Docker:** `~/solarmanager/app/.solarmanager_versions`
- **Nativ:** `/var/www/html/.solarmanager_versions`

```bash
cat ~/solarmanager/app/.solarmanager_versions
# Ausgabe:
# INSTALLED_BACKEND="backend-v1.0.0"
# INSTALLED_FRONTEND="frontend-v1.0.0"
```

# Backup & Restore

## Über die Oberfläche (empfohlen)

Unter **Einstellungen → Datensicherung** lassen sich Sicherungen erstellen, herunterladen, hochladen und wiederherstellen. Dort wird auch die automatische Sicherung eingestellt: Uhrzeit, Wochentage, wie viele Sicherungen bleiben, und ob eine Kopie auf einen USB-Datenträger oder per SFTP/FTP/FTPS auf einen Server geht.

- Gesichert werden `solardb` und `ocpp`.
- Ablage: nativ `/var/backups/solarmanager`, Docker `~/solarmanager/app/backups`. Der Ordner lässt sich unter „Ablage“ ändern; im Docker-Setup nur unterhalb von `/app` oder `/media`, sonst gehen die Sicherungen beim Neubau des Containers verloren.
- Vor jeder Wiederherstellung wird der aktuelle Stand automatisch gesichert (Eintrag „Vor Wiederherstellung“). Damit lässt sie sich rückgängig machen.
- Hochladen nimmt eigene Sicherungen (`.tar`) und einfache Dumps von `solardb` (`.sql`, `.sql.gz`) an, zum Beispiel vom alten Cron-Backup oder von einem anderen System beim Umzug.

### Docker: bestehende Installation nachrüsten

Neue Installationen bringen alles mit. Bei einer bestehenden Docker-Installation:

1. Für den USB-Stick in `~/solarmanager/docker-compose.yml` beim Dienst `solarmanager` unter `volumes:` ergänzen:
   ```yaml
         - /media:/media:rslave
   ```
2. `Dockerfile` aktualisieren und neu bauen (bringt den MariaDB-Client mit):
   ```bash
   cd ~/solarmanager
   curl -fsSL https://raw.githubusercontent.com/BBessler/Solarmanager/main/docker/Dockerfile -o Dockerfile
   docker compose build solarmanager && docker compose up -d
   ```
   Ohne Neubau installiert die Datensicherung den Client beim ersten Lauf selbst nach (Internet nötig, hält bis zum nächsten Neubau des Containers).

Der USB-Stick muss im Docker-Setup auf dem Host eingehängt sein, zum Beispiel unter `/media/solarmanager-usb`. Diesen Pfad dann in der Oberfläche wählen.

## Manuell auf der Kommandozeile

Backup von einem bestehenden Solarmanager ziehen und auf einem neuen System einspielen.

MariaDB läuft in beiden Installationsvarianten (Docker und Nativ) direkt auf dem Host — alle Befehle funktionieren ohne Docker-Umwege.

## Zugangsdaten

- **DB-User:** `pi`
- **DB-Passwort:** `solarmanager` (Standard, falls bei der Installation nicht geändert)

Bei allen Befehlen mit `-p` wird das Passwort nach Ausführung abgefragt.

## 1. Backup erstellen (Quell-System)

Die Solarmanager-Datenbank `solardb` sichern:

```bash
mysqldump -u pi -p solardb > solardb_backup.sql
```

Falls `pi` keinen Zugriff hat, mit root:

```bash
sudo mysqldump solardb > solardb_backup.sql
```

### Komprimiertes Backup (bei großen Datenbanken)

```bash
mysqldump -u pi -p solardb | gzip > solardb_backup.sql.gz
```

## 2. Backup auf das Ziel-System übertragen

### Per SCP (SSH)

```bash
scp solardb_backup.sql pi@192.168.178.10:~/
```

### Direkt per Pipe (Backup + Restore in einem Schritt)

```bash
mysqldump -u pi -p solardb | ssh pi@192.168.178.10 "mysql -u pi -p solardb"
```

### Per USB-Stick

1. Backup auf USB-Stick kopieren:
   ```bash
   cp solardb_backup.sql /media/usb/
   ```
2. USB-Stick am Ziel-System einstecken und Datei kopieren:
   ```bash
   cp /media/usb/solardb_backup.sql ~/
   ```

## 3. Backup einspielen (Ziel-System)

### Solarmanager stoppen

**Docker:**
```bash
cd ~/solarmanager
docker compose down
```

**Nativ:**
```bash
sudo systemctl stop solarmanager.service
```

### Datenbank einspielen

```bash
mysql -u pi -p solardb < solardb_backup.sql
```

Falls `pi` keinen Zugriff hat:

```bash
sudo mysql solardb < solardb_backup.sql
```

Bei komprimierten Backups:

```bash
gunzip -c solardb_backup.sql.gz | mysql -u pi -p solardb
```

### Solarmanager wieder starten

**Docker:**
```bash
cd ~/solarmanager
docker compose up -d
```

**Nativ:**
```bash
sudo systemctl start solarmanager.service
```

## 4. Prüfen

```bash
# MariaDB-Verbindung testen
mysql -u pi -p -e "USE solardb; SHOW TABLES;"

# Logs prüfen (Docker)
cd ~/solarmanager
docker compose logs -f

# Logs prüfen (Nativ)
sudo journalctl -u solarmanager.service -f
```

## Passwörter

Die Datenbank enthält Passwörter für konfigurierte Geräte (Wallbox, PV-Anlage, Akku, etc.) in den Options-Tabellen. Diese werden beim Backup/Restore 1:1 übernommen.

Falls auf dem Ziel-System ein anderes **Datenbank-Passwort** vergeben wurde:

1. DB-Passwort auf dem Ziel-System anpassen:
   ```bash
   sudo mysql -e "ALTER USER 'pi'@'%' IDENTIFIED BY 'passwort-vom-quellsystem'; FLUSH PRIVILEGES;"
   ```

2. Oder die Konfiguration anpassen:
   - **Docker:** `~/solarmanager/.env` → `MYSQL_PASSWORD=...`
   - **Nativ:** Keine Änderung nötig (Passwort steht in der DB)

Danach Solarmanager neu starten.

## Hinweise

- InfluxDB-Daten (Zeitreihen/Statistiken) sind in MariaDB nicht enthalten und müssen separat migriert werden, falls vorhanden.

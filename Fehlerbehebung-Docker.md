# Fehlerbehebung (Docker)

Was tun, wenn der Solarmanager im Docker-Setup nicht läuft. Zuerst immer den Stand prüfen, siehe [Status prüfen (Docker)](Status-Docker). Alle Befehle im Ordner `~/solarmanager`.

```bash
cd ~/solarmanager
docker compose ps
docker compose logs --tail=100 solarmanager
```

## Docker selbst läuft nicht

**Symptom:** `docker compose ps` meldet `Cannot connect to the Docker daemon`.

```bash
sudo systemctl status docker
sudo systemctl enable --now docker
```

**Symptom:** `permission denied while trying to connect to the Docker daemon socket`

Der Benutzer ist nicht in der Gruppe `docker`. Das Setup trägt ihn ein, die Änderung gilt aber erst nach einer neuen Anmeldung.

```bash
sudo usermod -aG docker $USER
# danach ab- und wieder anmelden (oder: newgrp docker)
```

**Symptom:** `docker: 'compose' is not a docker command`

Es fehlt das Compose-Plugin (altes `docker-compose` mit Bindestrich reicht nicht):

```bash
sudo apt install docker-compose-plugin
```

## Container startet immer wieder neu

`docker compose ps` zeigt `Restarting` oder der Container ist nach Sekunden wieder weg. Die Ursache steht im Log:

```bash
docker compose logs --tail=100 solarmanager
```

| Meldung im Log | Ursache | Abhilfe |
|---|---|---|
| `Unable to connect to any of the specified MySQL hosts` | MariaDB läuft nicht | `sudo systemctl status mariadb` → `sudo systemctl enable --now mariadb` |
| `Access denied for user 'pi'` | Passwort in `.env` passt nicht zu MariaDB | `MYSQL_PASSWORD` in `~/solarmanager/.env` prüfen. Passwort in MariaDB neu setzen: `sudo mysql -e "ALTER USER 'pi'@'%' IDENTIFIED BY 'passwort'; FLUSH PRIVILEGES;"` |
| `address already in use` (Port 8080) | Ein anderer Prozess belegt den Port | `sudo ss -tlnp \| grep 8080` zeigt ihn |
| `Solarmanager.dll` nicht gefunden / Container endet sofort | Backend-Dateien fehlen, z. B. nach einem abgebrochenen Update | `ls ~/solarmanager/app/Solarmanager.dll`. Fehlt sie: `./update_docker.sh --force` |
| `Unknown database 'solardb'` | Datenbank fehlt (neue MariaDB) | `sudo mysql -e "CREATE DATABASE solardb; CREATE DATABASE ocpp;"` — das Backend legt die Tabellen beim Start an |

Nach der Abhilfe:

```bash
docker compose up -d
```

## Oberfläche nicht erreichbar, Backend läuft

Der Container `solarmanager` läuft, aber der Browser zeigt nichts oder `502 Bad Gateway`.

```bash
docker compose ps caddy
docker compose logs --tail=50 caddy
```

- **`502 Bad Gateway`:** Caddy läuft, das Backend antwortet nicht. Weiter oben unter „Container startet immer wieder neu“ nachsehen, oder das Backend ist noch am Starten (bis zu einer Minute).
- **Port 80 oder 443 belegt:** Caddy startet nicht, wenn dort schon etwas lauscht, meist ein Apache, der noch auf Port 80 steht. `sudo ss -tlnp | grep ':80 '` zeigt den Prozess. Das Setup stellt Apache (für phpMyAdmin) auf Port 8081 um, siehe `/etc/apache2/ports.conf`.
- **Zertifikatswarnung im Browser:** Bei „Self-Signed“ normal, einmal bestätigen.
- **Antwortet das Backend direkt?** `curl -s -o /dev/null -w "%{http_code}" http://localhost:8080/` — `404` ist in Ordnung (das Backend hat keine Startseite), `000` heißt: nicht erreichbar.

## Bauen des Images schlägt fehl

`docker compose build` bricht ab (apt- oder pip-Fehler). Meist Netzwerk oder DNS:

```bash
ping -c 2 deb.debian.org
docker compose build --no-cache
```

Das Setup trägt in `/etc/docker/daemon.json` die DNS-Server 8.8.8.8 und 8.8.4.4 ein. Fehlt die Datei, anlegen und Docker neu starten: `sudo systemctl restart docker`.

## Kein Platz mehr

Volle SD-Karte lässt MariaDB und das Backend beim Schreiben scheitern.

```bash
df -h /
docker system df
docker image prune -a      # nicht mehr verwendete Images löschen
```

Dazu alte Sicherungen unter `~/solarmanager/app/backups` entfernen oder unter **Einstellungen → Datensicherung** die Anzahl der aufbewahrten Sicherungen senken.

## Nach einem Update läuft nichts mehr

Wie das Update ausgegangen ist, zeigt [Status prüfen (Docker), Abschnitt 3](Status-Docker#3-wie-ist-das-letzte-update-ausgegangen). Läuft das Backend mit der neuen Version nicht, die alte zurückspielen:

```bash
./update_docker.sh --backend-version=backend-2026.09.20 --frontend-version=frontend-2026.09.20
```

Die installierten Tags stehen in `~/solarmanager/app/.solarmanager_versions`, alle verfügbaren unter den [Releases](https://github.com/BBessler/Solarmanager/releases).

## Nach der Wiederherstellung einer Sicherung

Der Container startet nach der Wiederherstellung von selbst neu, das ist gewollt. Kommt er nicht hoch, im Log nachsehen (oben). Der Stand von vor der Wiederherstellung liegt als Sicherung „Vor Wiederherstellung“ unter **Einstellungen → Datensicherung** und lässt sich genauso zurückspielen.

## Datenbank: nicht erreichbar oder kaputt?

Beides zeigt sich als Fehler beim Start oder als leere Anzeige. Welcher Fall vorliegt, sagt das Backend-Log:

```bash
cd ~/solarmanager
docker compose logs --tail=200 solarmanager | grep -iE "mysql|innodb|corrupt|crashed"
```

| Meldung im Log | Bedeutung |
|---|---|
| `Unable to connect to any of the specified MySQL hosts`, `Connection refused` | MariaDB läuft nicht. Nicht kaputt, nur nicht erreichbar. |
| `Access denied for user 'pi'` | MariaDB läuft, das Passwort passt nicht (siehe Tabelle oben). |
| `Unknown database 'solardb'` | MariaDB läuft, die Datenbank fehlt (siehe Tabelle oben). |
| `Index for table '…' is corrupt` (Fehler 1034), `Table '…' is marked as crashed`, `InnoDB: Database page corruption`, `Got error … from storage engine` | Datenbank beschädigt. |
| `Fatal error encountered during command execution` | Der Connector versteckt den echten Fehler; im Log ein paar Zeilen weiter steht meist einer der obigen. |
| MariaDB selbst startet nicht, `journalctl -u mariadb` zeigt `InnoDB: Assertion failure` oder `Plugin 'InnoDB' init function returned error` | Datenbank so beschädigt, dass MariaDB den Start abbricht. |

### Schritt 1: Ist MariaDB erreichbar?

```bash
mysql -u pi -p -e "SELECT 1"
```

Kommt `Can't connect to local server through socket` oder `Connection refused`, läuft MariaDB nicht:

```bash
sudo systemctl status mariadb
sudo systemctl enable --now mariadb
sudo journalctl -u mariadb -n 50 --no-pager     # wenn der Start scheitert
```

Startet MariaDB und `SELECT 1` antwortet, war die Datenbank nur nicht erreichbar. Der Solarmanager verbindet sich von selbst wieder.

### Schritt 2: Tabellen prüfen

MariaDB läuft, das Log meldet trotzdem einen Datenbankfehler:

```bash
mysqlcheck -u pi -p --check solardb
```

Jede Tabelle meldet `OK` oder den Fehler. Bei einer großen Datenbank (mehrere GB) dauert das einige Minuten bis eine Stunde, der Solarmanager läuft währenddessen weiter.

### Schritt 3: Reparieren

**Nur ein Index ist defekt** (`Index for table 'PVDaten' is corrupt`): Der Index lässt sich neu bauen, ohne Datenverlust und bei laufendem Solarmanager. Welcher es ist, zeigt ein Scan je Index — der defekte bricht mit Fehler 1034 ab:

```sql
SHOW INDEX FROM PVDaten;
SELECT COUNT(*) FROM PVDaten FORCE INDEX(PRIMARY);              -- läuft das durch, sind die Daten heil
SELECT COUNT(*) FROM PVDaten FORCE INDEX(IX_PVDaten_OptionPhotoVoltaikID);
ALTER TABLE PVDaten DROP INDEX IX_PVDaten_OptionPhotoVoltaikID;
ALTER TABLE PVDaten ADD INDEX IX_PVDaten_OptionPhotoVoltaikID (OptionPhotoVoltaikID), ALGORITHM=INPLACE, LOCK=NONE;
```

Der Neubau dauert bei Millionen Zeilen einige Minuten. Bricht er unter Last ab (`Got error 106 … from storage engine InnoDB`), einfach noch einmal ausführen.

**MariaDB startet nicht:** Das Recovery-Script `install/RepairDB.sh` aus dem Backend-Repository startet MariaDB mit `innodb_force_recovery`, exportiert die betroffenen Tabellen und legt sie neu an. Die Tabellen vorher im Script eintragen (`RECOVERY_TABLES`).

**Nichts hilft:** Die letzte Sicherung einspielen (**Einstellungen → Datensicherung**). Dafür muss MariaDB laufen. Startet sie gar nicht mehr, das Datenverzeichnis beiseitelegen und leer neu anlegen — **alle Daten sind danach weg, nur die Sicherung bringt sie zurück:**

```bash
sudo systemctl stop mariadb
sudo mv /var/lib/mysql /var/lib/mysql.kaputt
sudo mariadb-install-db --user=mysql --datadir=/var/lib/mysql
sudo systemctl start mariadb
sudo mysql -e "CREATE USER IF NOT EXISTS 'pi'@'%' IDENTIFIED BY 'passwort'; GRANT ALL PRIVILEGES ON *.* TO 'pi'@'%' WITH GRANT OPTION; CREATE DATABASE solardb; CREATE DATABASE ocpp; FLUSH PRIVILEGES;"
```

Danach den Solarmanager starten, die Sicherung unter **Einstellungen → Datensicherung** hochladen und wiederherstellen.

### Ursache

Auf dem Raspberry Pi steckt hinter einer beschädigten Datenbank fast immer die SD-Karte oder ein Stromausfall beim Schreiben. Hinweise:

```bash
sudo grep -iE 'corrupt|checksum|crash' /var/log/mysql/error.log | tail -n 40
df -h /var/lib/mysql
```

Kommt es wieder, ist die Reparatur nur Symptombehandlung: SD-Karte tauschen oder auf eine USB-SSD umziehen, und die automatische Sicherung einschalten.

## docker-compose.yml fehlt

Siehe [Update (Docker)](Update-Docker#docker-composeyml-fehlt).

## Zeit stimmt nicht

Prognose und Kalender rechnen mit der Zeit des Containers. Sie kommt aus `TZ=` in `~/solarmanager/.env` (Standard `Europe/Berlin`). Nach einer Änderung:

```bash
docker compose up -d
```

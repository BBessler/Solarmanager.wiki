# Fehlerbehebung (Nativ)

Was tun, wenn der Solarmanager in der nativen Installation nicht läuft. Zuerst immer den Stand prüfen, siehe [Status prüfen (Nativ)](Status-Nativ).

```bash
sudo systemctl status solarmanager
sudo journalctl -u solarmanager -n 100 --no-pager
```

## Dienst startet nicht

`systemctl status` zeigt `failed` oder `activating (auto-restart)`. Der Dienst versucht es alle paar Sekunden erneut (`Restart=always`), die Ursache steht im Journal:

| Meldung im Journal | Ursache | Abhilfe |
|---|---|---|
| `dotnet: command not found` oder Exit-Code `203/EXEC` | .NET fehlt oder ist nicht im Pfad | `dotnet --version` als Benutzer `pi`. Fehlt es: Update-Script laufen lassen, es installiert .NET nach (`./update.sh`) |
| `Solarmanager.dll` nicht gefunden | Backend-Dateien fehlen, z. B. nach einem abgebrochenen Update | `ls /var/www/html/backend/Solarmanager.dll`. Fehlt sie: Update erneut, notfalls `./update.sh` mit „Trotzdem neu installieren“ |
| `Unable to connect to any of the specified MySQL hosts` | MariaDB läuft nicht | `sudo systemctl status mariadb` → `sudo systemctl enable --now mariadb` |
| `Access denied for user 'pi'` | Passwort in `appsettings.json` passt nicht zu MariaDB | `ConnectionDb` in `/var/www/html/backend/appsettings.json` prüfen. Passwort in MariaDB neu setzen: `sudo mysql -e "ALTER USER 'pi'@'%' IDENTIFIED BY 'passwort'; FLUSH PRIVILEGES;"` |
| `address already in use` (Port 5000) | Eine zweite Instanz läuft, meist von Hand gestartet | `sudo ss -tlnp \| grep 5000` zeigt sie; Prozess beenden |
| `JsonReaderException` beim Start | `appsettings.json` ist nach dem Bearbeiten kein gültiges JSON mehr | Datei prüfen (Kommas, Anführungszeichen), z. B. mit `python3 -m json.tool appsettings.json` |
| `Permission denied` auf Dateien unter `/var/www/html` | Dateien gehören `root`, z. B. nach manuellem Entpacken mit `sudo` | `sudo chown -R pi:pi /var/www/html` |
| `Unknown database 'solardb'` | Datenbank fehlt | `sudo mysql -e "CREATE DATABASE solardb; CREATE DATABASE ocpp;"` — das Backend legt die Tabellen beim Start an |

Ist der Dienst nur deaktiviert (`inactive (dead)`, `disabled`):

```bash
sudo systemctl enable --now solarmanager
```

## Oberfläche nicht erreichbar

Die Oberfläche liefert Apache aus, das Backend antwortet auf Port 5000 und wird von Apache auf Port 90 weitergereicht.

```bash
sudo systemctl status apache2
sudo ss -tlnp | grep -E ':80 |:90 |:5000 '
```

- **Seite lädt nicht:** Apache läuft nicht → `sudo systemctl enable --now apache2`. Port 80 belegt? `ss` zeigt den Prozess.
- **Seite lädt, meldet aber „Backend nicht erreichbar“:** Das Backend ist aus (oben) oder `config.json` zeigt auf die falsche Adresse. In `/var/www/html/config.json` muss `API_URL` auf `http://<IP des Pi>:90/` stehen. Nach einem Wechsel der IP-Adresse anpassen.
- **Antwortet das Backend direkt?** `curl -s -o /dev/null -w "%{http_code}" http://localhost:5000/healthz` — `200` ist gut, `000` heißt: nicht erreichbar.

Siehe auch [Status prüfen (Nativ): Oberfläche lädt nicht, Backend läuft aber](Status-Nativ#oberfläche-lädt-nicht-backend-läuft-aber).

## Update hängt oder ist fehlgeschlagen

Das Update läuft als eigene systemd-Unit weiter, auch wenn das Backend neu startet:

```bash
systemctl status solarmanager-update
cat /var/log/solarmanager/update.state
tail -n 50 /var/log/solarmanager/update.log
```

Wie das Update ausgegangen ist, zeigt [Status prüfen (Nativ), Abschnitt 3](Status-Nativ#3-wie-ist-das-letzte-update-ausgegangen). Läuft das Backend mit der neuen Version nicht, die alte zurückspielen:

```bash
wget -O update_solarmanager.sh https://raw.githubusercontent.com/BBessler/Solarmanager/main/install/update_solarmanager.sh
chmod +x update_solarmanager.sh
./update_solarmanager.sh --backend-version=backend-2026.09.20 --frontend-version=frontend-2026.09.20
```

Die installierten Tags stehen in `/var/www/html/.solarmanager_versions`, alle verfügbaren unter den [Releases](https://github.com/BBessler/Solarmanager/releases).

## Kein Platz mehr

Volle SD-Karte lässt MariaDB und das Backend beim Schreiben scheitern.

```bash
df -h /
sudo journalctl --vacuum-size=100M
sudo apt clean
```

Dazu alte Sicherungen unter `/var/backups/solarmanager` entfernen oder unter **Einstellungen → Datensicherung** die Anzahl der aufbewahrten Sicherungen senken.

## Nach der Wiederherstellung einer Sicherung

Die Wiederherstellung stoppt den Dienst nur kurz für den Tausch der Tabellen und startet ihn wieder. Bleibt er danach aus, im Journal nachsehen (oben). Der Stand von vor der Wiederherstellung liegt als Sicherung „Vor Wiederherstellung“ unter **Einstellungen → Datensicherung** und lässt sich genauso zurückspielen. Konnte das Backend nach dem Tausch nicht starten, liegen die alten Tabellen zusätzlich in den Datenbanken `solardb_vorher` und `ocpp_vorher`.

## Datenbank: nicht erreichbar oder kaputt?

Beides zeigt sich als Fehler beim Start oder als leere Anzeige. Welcher Fall vorliegt, sagt das Backend-Log:

```bash
sudo journalctl -u solarmanager -n 200 --no-pager | grep -iE "mysql|innodb|corrupt|crashed"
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

## Zeit stimmt nicht

Prognose und Kalender rechnen mit der Systemzeit:

```bash
timedatectl
sudo timedatectl set-timezone Europe/Berlin
```

Ohne Internet beim Start hat der Pi keine Uhr — dann stimmt die Zeit erst, wenn NTP durchkommt.

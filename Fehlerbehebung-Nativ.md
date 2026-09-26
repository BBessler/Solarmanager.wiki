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

## MariaDB startet nicht (z. B. nach Stromausfall)

```bash
sudo systemctl status mariadb
sudo journalctl -u mariadb -n 50 --no-pager
```

Meldet das Log beschädigte InnoDB-Tabellen, hilft das Recovery-Script `install/RepairDB.sh` aus dem Backend-Repository. Vorher die Datenbank sichern, sofern MariaDB noch antwortet (siehe [Backup & Restore](Backup-Restore)).

## Zeit stimmt nicht

Prognose und Kalender rechnen mit der Systemzeit:

```bash
timedatectl
sudo timedatectl set-timezone Europe/Berlin
```

Ohne Internet beim Start hat der Pi keine Uhr — dann stimmt die Zeit erst, wenn NTP durchkommt.

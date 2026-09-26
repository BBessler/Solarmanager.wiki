# Status prüfen (Nativ)

Hier siehst du bei der nativen Installation (ohne Docker), ob der Solarmanager läuft, was er gerade tut und wie das letzte Update ausgegangen ist.

Alle Befehle laufen auf dem Gerät, auf dem der Solarmanager installiert ist (z. B. dem Raspberry Pi). Melde dich dort per SSH an, zum Beispiel mit:

```bash
ssh pi@solarmanager.local
```

> **Hinweis:** Das Backend läuft als Dienst `solarmanager.service`, die Dateien liegen unter `/var/www/html`. Die Oberfläche liefert Apache aus.

---

## 1. Läuft der Solarmanager?

```bash
sudo systemctl status solarmanager.service
```

Wichtig ist die Zeile **Active**:

| Anzeige | Bedeutung |
|---------|-----------|
| `active (running)` | Läuft. |
| `activating (auto-restart)` | Startet immer wieder neu. Die Ursache steht in den Logs (Schritt 2). |
| `inactive (dead)` | Ist gestoppt. Starten mit `sudo systemctl start solarmanager.service`. |
| `failed` | Ist abgestürzt. Ursache in den Logs (Schritt 2), dann neu starten (siehe unten). |

Beenden der Anzeige mit **q**.

Die Oberfläche braucht außerdem Apache und die Datenbank MariaDB:

```bash
sudo systemctl status apache2 mariadb
```

Beide sollten `active (running)` zeigen.

---

## 2. Was macht der Solarmanager gerade? (Logs)

Die letzten 100 Zeilen anzeigen und danach live mitlesen:

```bash
sudo journalctl -u solarmanager.service -n 100 -f
```

Beenden mit **Strg + C**. Der Solarmanager läuft dabei weiter.

Nur die Meldungen seit dem letzten Start:

```bash
sudo journalctl -u solarmanager.service -b
```

---

## 3. Wie ist das letzte Update ausgegangen?

Ein Update über die Oberfläche läuft als eigener Dienst `solarmanager-update`. Sein Ergebnis steht in zwei Dateien.

**Ergebnis:**

```bash
cat /var/log/solarmanager/update.state
```

| Ausgabe | Bedeutung |
|---------|-----------|
| `success` | Update erfolgreich. |
| `failed` | Update fehlgeschlagen. Das Protokoll zeigt den Grund. |
| `running` | Update läuft noch. |

**Protokoll (letzte 50 Zeilen):**

```bash
tail -n 50 /var/log/solarmanager/update.log
```

> Meldet einer der Befehle `No such file or directory`, liegen die Dateien im Ausweichordner. Nimm dann denselben Befehl mit `/tmp/solarmanager/` statt `/var/log/solarmanager/`.

**Läuft das Update gerade noch?**

```bash
systemctl status solarmanager-update.service
```

Zeigt der Befehl `could not be found`, läuft kein Update, das ist normal.

---

## 4. Welche Version ist installiert?

```bash
cat /var/www/html/.solarmanager_versions
```

Beispiel-Ausgabe:

```
INSTALLED_BACKEND="backend-2026.09.26"
INSTALLED_FRONTEND="frontend-2026.09.26"
```

---

## 5. Antwortet das Backend?

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:5000/healthz
```

| Ausgabe | Bedeutung |
|---------|-----------|
| `200` | Das Backend läuft und antwortet. |
| `404` | Das Backend läuft (ältere Version ohne diese Prüfadresse). |
| `000` | Keine Antwort. Prüfe Schritt 1 und 2. |

---

## Häufige Meldungen

### Solarmanager neu starten

```bash
sudo systemctl restart solarmanager.service
```

### Oberfläche lädt nicht, Backend läuft aber

Apache neu starten:

```bash
sudo systemctl restart apache2
```

---

Siehe auch: [Update Nativ](Update-Nativ) · [Native Installation](Installation-Nativ) · [Status prüfen (Docker)](Status-Docker)

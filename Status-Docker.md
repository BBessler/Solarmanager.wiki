# Status prüfen (Docker)

Hier siehst du, ob der Solarmanager im Docker läuft, was er gerade tut und wie das letzte Update ausgegangen ist.

Alle Befehle laufen auf dem Gerät, auf dem Docker installiert ist (z. B. dem Raspberry Pi). Melde dich dort per SSH an, zum Beispiel mit:

```bash
ssh pi@solarmanager.local
```

> **Hinweis:** Die Installation liegt im Ordner `~/solarmanager`, der Container heißt `solarmanager`.

---

## 1. Läuft der Solarmanager?

```bash
cd ~/solarmanager
docker compose ps
```

Wichtig ist die Spalte **STATUS**:

| Anzeige | Bedeutung |
|---------|-----------|
| `Up 2 hours` | Läuft. |
| `Restarting` | Startet immer wieder neu. Die Ursache steht in den Logs (Schritt 2). |
| `Exited` | Ist gestoppt. Starten mit `docker compose up -d`. |
| Zeile fehlt | Der Container ist nicht angelegt. Starten mit `docker compose up -d`. |

Neben `solarmanager` siehst du auch `solarmanager-proxy` (Caddy, liefert die Oberfläche aus) und `solarmanager-portainer`. Beide sollten ebenfalls `Up` zeigen.

---

## 2. Was macht der Solarmanager gerade? (Logs)

Die letzten 100 Zeilen anzeigen und danach live mitlesen:

```bash
cd ~/solarmanager
docker compose logs -f --tail 100 solarmanager
```

Beenden mit **Strg + C**. Der Solarmanager läuft dabei weiter.

---

## 3. Wie ist das letzte Update ausgegangen?

Ein Update über die Oberfläche läuft im Container. Sein Ergebnis steht in zwei Dateien.

**Ergebnis:**

```bash
docker exec solarmanager cat /var/log/solarmanager/update.state
```

| Ausgabe | Bedeutung |
|---------|-----------|
| `success` | Update erfolgreich. |
| `failed` | Update fehlgeschlagen. Das Protokoll zeigt den Grund. |
| `running` | Update läuft noch. |

**Protokoll (letzte 50 Zeilen):**

```bash
docker exec solarmanager tail -n 50 /var/log/solarmanager/update.log
```

> Meldet einer der Befehle `No such file or directory`, liegen die Dateien im Ausweichordner. Nimm dann denselben Befehl mit `/tmp/solarmanager/` statt `/var/log/solarmanager/`.

---

## 4. Welche Version ist installiert?

```bash
cat ~/solarmanager/app/.solarmanager_versions
```

Beispiel-Ausgabe:

```
INSTALLED_BACKEND="beta-backend-2026.09.26"
INSTALLED_FRONTEND="beta-frontend-2026.09.26"
```

---

## 5. Antwortet das Backend?

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/
```

| Ausgabe | Bedeutung |
|---------|-----------|
| eine Zahl wie `200` oder `404` | Das Backend läuft und antwortet. |
| `000` | Keine Antwort. Prüfe Schritt 1 und 2. |

---

## 6. Status im Browser (Portainer)

Ohne Befehle geht es auch über **Portainer**:

1. Im Browser `https://solarmanager.local:9443` öffnen. Eine Zertifikatswarnung beim ersten Aufruf kannst du bestätigen.
2. Anmelden.
3. Links auf **Containers** klicken.
4. Beim Container `solarmanager` siehst du den Status. Über das Symbol **Logs** kommst du zu den Logs.

---

## Häufige Meldungen

### `tar: … Cannot open: Permission denied` beim `update_docker.sh`

Dateien unter `~/solarmanager/app` gehören nicht deinem Benutzer. Aktuelle Versionen von `update_docker.sh` korrigieren das selbst und fragen dafür nach dem `sudo`-Passwort. Falls nicht, einmal ausführen:

```bash
sudo chown -R pi:pi ~/solarmanager/app
```

Danach das Update erneut starten.

### Solarmanager neu starten

```bash
cd ~/solarmanager
docker compose restart solarmanager
```

---

Siehe auch: [Update Docker](Update-Docker) · [Installation mit Docker](Installation-Docker) · [Status prüfen (Nativ)](Status-Nativ)

# Installation auf TrueNAS SCALE

Der Solarmanager läuft auf TrueNAS SCALE als **Custom App** (Docker Compose). Alles steckt in einer App:

- **MariaDB** (Datenbank, nur lokal erreichbar)
- **Solarmanager Backend** (.NET 10)
- **Caddy** (liefert die Oberfläche aus und leitet API-Aufrufe ans Backend)

Ein Raspberry Pi ist dafür nicht nötig. Grundlage der Anleitung ist eine laufende Installation auf TrueNAS 25.10.

> Stand: 08.12.2026, Backend/Frontend 2026.12.01

## Voraussetzungen

- TrueNAS SCALE **24.10 oder neuer** (ab 24.10 laufen Apps mit Docker)
- Ein Pool für die App-Daten, in den Beispielen `tank` – überall durch den eigenen Pool-Namen ersetzen
- Zugriff auf die TrueNAS-Shell: **System → Shell** (als `root`, alternativ `sudo -i`)
- Auf dem TrueNAS frei: Port **8080** (Oberfläche), **5080** und **3306** (nur intern genutzt) sowie
  **1883** und **8883** (eingebauter MQTT-Broker des Solarmanagers)

> **MQTT:** Läuft auf dem TrueNAS schon ein MQTT-Broker (z. B. die App Mosquitto auf 1883), belegen beide
> denselben Port. Dann den Solarmanager-Broker nicht nutzen bzw. den anderen Broker auf einen anderen Port legen.

> **Warum Host-Netzwerk?** Die App läuft im Netzwerk des TrueNAS (`network_mode: host`). Der Solarmanager
> spricht Geräte im Heimnetz direkt an (Modbus, Wechselrichter, Akkus), Wallboxen verbinden sich per OCPP zu ihm,
> und die Netzwerkprüfung nutzt ARP. Das funktioniert im Host-Netzwerk ohne Portfreigaben.
> Die Datenbank und das Backend lauschen dabei nur auf `127.0.0.1` und sind von außen nicht erreichbar.

## Architektur

```
                 TrueNAS (Host-Netzwerk)
  Port 8080 ──── Caddy ──┬── Dateien der Oberfläche (/srv/wwwroot)
                         └── API, Swagger ──► Backend 127.0.0.1:5080
                                                   │
                                          MariaDB 127.0.0.1:3306
                                          (Datenbanken solardb + ocpp)

  /mnt/tank/apps/solarmanager/
     ├── app/            Backend (Release-Archiv), Volume /app
     │    └── wwwroot/   Frontend (Release-Archiv)
     ├── db/             MariaDB-Daten
     ├── image/          Dockerfile zum Bauen des Images
     ├── Caddyfile
     └── init.sql
```

## 1. Ordner anlegen

Am einfachsten über **Datasets → Add Dataset** ein Dataset `apps/solarmanager` mit dem Preset **Apps** anlegen.
Danach in der Shell:

```bash
B=/mnt/tank/apps/solarmanager
mkdir -p $B/app/wwwroot $B/db $B/image
```

> **Hinweis:** Kein Dataset mit dem Preset **SMB** verwenden. Dessen NFSv4-Rechte (`aclmode restricted`)
> verbieten `chmod`, was beim Einrichten der Datenbank-Dateien zu Problemen führen kann.

## 2. Image bauen

Das Image enthält die .NET-Laufzeit, Python (für die BMW-/Hyundai-Anbindung), den MariaDB-Client
(für die Datensicherung) und `iproute2`. Gebaut wird es aus dem Dockerfile des Repos:

```bash
cd /mnt/tank/apps/solarmanager/image
curl -fsSL https://raw.githubusercontent.com/BBessler/Solarmanager/main/docker/Dockerfile -o Dockerfile
docker build -t solarmanager:latest .
```

Der Build dauert einige Minuten. Prüfen:

```bash
docker images solarmanager
```

## 3. Solarmanager herunterladen

Die Befehle holen die neuesten stabilen Releases von Backend und Frontend:

```bash
B=/mnt/tank/apps/solarmanager
R=https://github.com/BBessler/Solarmanager/releases
REL=$(curl -fsSL "https://api.github.com/repos/BBessler/Solarmanager/releases?per_page=50")
BE=$(echo "$REL" | jq -r '[.[] | select(.prerelease == false and (.tag_name | startswith("backend-")))][0].tag_name')
FE=$(echo "$REL" | jq -r '[.[] | select(.prerelease == false and (.tag_name | startswith("frontend-")))][0].tag_name')
echo "Backend: $BE  Frontend: $FE"

curl -fsSL "$R/download/$BE/solarmanager-$BE.tar.gz" -o /tmp/sm-backend.tar.gz
curl -fsSL "$R/download/$FE/solarmanager-$FE.tar.gz" -o /tmp/sm-frontend.tar.gz
tar --no-same-owner -xzf /tmp/sm-backend.tar.gz -C $B/app
tar --no-same-owner -xzf /tmp/sm-frontend.tar.gz -C $B/app/wwwroot
rm -f $B/app/Solarmanager.staticwebassets.endpoints.json /tmp/sm-backend.tar.gz /tmp/sm-frontend.tar.gz

# Die Oberfläche spricht das Backend über dieselbe Adresse an
printf '{\n  "API_URL": "/",\n  "APP_ENV": "production"\n}\n' > $B/app/wwwroot/config.json
```

## 4. Caddyfile und Datenbank-Start anlegen

```bash
B=/mnt/tank/apps/solarmanager

cat > $B/Caddyfile <<'EOF'
{
	auto_https off
	admin off
}

:8080 {
	root * /srv/wwwroot
	@static file {
		try_files {path} {path}/index.html
	}
	handle @static {
		file_server
	}
	handle {
		reverse_proxy 127.0.0.1:5080
	}
}
EOF

cat > $B/init.sql <<'EOF'
CREATE DATABASE IF NOT EXISTS ocpp;
GRANT ALL PRIVILEGES ON *.* TO 'pi'@'%' WITH GRANT OPTION;
FLUSH PRIVILEGES;
EOF
```

`init.sql` läuft nur beim allerersten Start mit leerem `db`-Ordner. Es legt die zweite Datenbank `ocpp`
an und gibt dem Benutzer `pi` die Rechte, die der Solarmanager für seine Datenbank-Updates braucht.

## 5. App anlegen

Zwei Passwörter erzeugen (Datenbank-Benutzer `pi` und `root`):

```bash
openssl rand -base64 18; openssl rand -base64 18
```

Dann in der Oberfläche: **Apps → Discover Apps → ⋮ (oben rechts) → Install via YAML**.
Name: `solarmanager`. Folgendes YAML einfügen und anpassen:

- `tank` → eigener Pool
- `DB_PASSWORT` (dreimal, überall gleich) und `ROOT_PASSWORT` → die erzeugten Passwörter

```yaml
services:
  db:
    image: mariadb:11.4
    container_name: solarmanager-db
    network_mode: host
    restart: unless-stopped
    command: ["--bind-address=127.0.0.1"]
    environment:
      MARIADB_DATABASE: solardb
      MARIADB_USER: pi
      MARIADB_PASSWORD: DB_PASSWORT
      MARIADB_ROOT_PASSWORD: ROOT_PASSWORT
      TZ: Europe/Berlin
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 10s
      timeout: 5s
      retries: 30
    volumes:
      - /mnt/tank/apps/solarmanager/db:/var/lib/mysql
      - /mnt/tank/apps/solarmanager/init.sql:/docker-entrypoint-initdb.d/init.sql:ro

  solarmanager:
    image: solarmanager:latest
    pull_policy: never
    container_name: solarmanager
    network_mode: host
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy
    environment:
      ASPNETCORE_ENVIRONMENT: Production
      ASPNETCORE_URLS: http://127.0.0.1:5080
      ConnectionStrings__ConnectionDb: "server=127.0.0.1;database=solardb;user=pi;password=DB_PASSWORT;Max Pool Size=500;"
      ConnectionStrings__MySQLServer_OCPP: "server=127.0.0.1;database=ocpp;user=pi;password=DB_PASSWORT;Max Pool Size=500;"
      TZ: Europe/Berlin
    volumes:
      - /mnt/tank/apps/solarmanager/app:/app
      - /etc/localtime:/etc/localtime:ro

  proxy:
    image: caddy:2.10-alpine
    container_name: solarmanager-proxy
    network_mode: host
    restart: unless-stopped
    depends_on:
      - solarmanager
    environment:
      TZ: Europe/Berlin
    volumes:
      - /mnt/tank/apps/solarmanager/Caddyfile:/etc/caddy/Caddyfile:ro
      - /mnt/tank/apps/solarmanager/app/wwwroot:/srv/wwwroot:ro
```

> **Wichtig:** `pull_policy: never` muss stehen bleiben. Das Image `solarmanager:latest` gibt es nur lokal;
> ohne diese Zeile versucht TrueNAS es aus dem Internet zu laden und der Start schlägt fehl.

Mit **Save** wird die App angelegt und gestartet. Beim ersten Start legt der Solarmanager alle Tabellen an,
das dauert etwa eine Minute.

## 6. Aufrufen

| Dienst | Adresse |
|--------|---------|
| Oberfläche | `http://<IP-des-TrueNAS>:8080` |
| API / Swagger | `http://<IP-des-TrueNAS>:8080/swagger` |

Danach wie gewohnt die Einrichtung in der Oberfläche durchführen (siehe [Unterstützte Geräte](Unterstützte-Geräte)).

> **Hinweis:** Die Oberfläche läuft hier ohne HTTPS. Für den Zugriff von unterwegs ein VPN (z. B. der Fritz!Box)
> nutzen, den Port nicht ins Internet freigeben.

## Update

1. In der Oberfläche eine **Datensicherung** erstellen (siehe [Backup & Restore](Backup-Restore)).
2. App stoppen: **Apps → solarmanager → Stop**.
3. In der Shell die alte Fassung sichern und die neue entpacken:

```bash
B=/mnt/tank/apps/solarmanager
cp -a $B/app $B/app.vorher        # Rückfall, nach erfolgreichem Update löschen

R=https://github.com/BBessler/Solarmanager/releases
REL=$(curl -fsSL "https://api.github.com/repos/BBessler/Solarmanager/releases?per_page=50")
BE=$(echo "$REL" | jq -r '[.[] | select(.prerelease == false and (.tag_name | startswith("backend-")))][0].tag_name')
FE=$(echo "$REL" | jq -r '[.[] | select(.prerelease == false and (.tag_name | startswith("frontend-")))][0].tag_name')
echo "Backend: $BE  Frontend: $FE"
curl -fsSL "$R/download/$BE/solarmanager-$BE.tar.gz" -o /tmp/sm-backend.tar.gz
curl -fsSL "$R/download/$FE/solarmanager-$FE.tar.gz" -o /tmp/sm-frontend.tar.gz
tar --no-same-owner -xzf /tmp/sm-backend.tar.gz -C $B/app
tar --no-same-owner -xzf /tmp/sm-frontend.tar.gz -C $B/app/wwwroot
rm -f $B/app/Solarmanager.staticwebassets.endpoints.json /tmp/sm-backend.tar.gz /tmp/sm-frontend.tar.gz
printf '{\n  "API_URL": "/",\n  "APP_ENV": "production"\n}\n' > $B/app/wwwroot/config.json
```

4. App starten: **Apps → solarmanager → Start**. Datenbank-Updates laufen beim Start automatisch.

**Image neu bauen** ist nur nötig, wenn sich das Dockerfile im Repo geändert hat, z. B. bei einem Wechsel
der .NET-Hauptversion (Schritt 2 wiederholen, danach App neu starten).

**Zurück zur alten Fassung:** App stoppen, `rm -rf $B/app && mv $B/app.vorher $B/app`, App starten.
Hat das neue Backend die Datenbank bereits aktualisiert, zusätzlich die Datensicherung aus Schritt 1 einspielen.

## Testinstanz (optional)

Eine zweite App (z. B. für Beta-Versionen) darf nicht dieselben Ports im Host-Netzwerk belegen. Bewährt hat sich:

- eigener Ordner `/mnt/tank/apps/solarmanager-test` mit eigenem `db`-Ordner und eigenen Passwörtern
- **ohne** `network_mode: host`, stattdessen `ports: ["8090:80"]` am Proxy, Caddyfile mit `:80` und
  `reverse_proxy solarmanager:8080`, Backend mit `ASPNETCORE_URLS: http://+:8080`
- Verbindungen zur Datenbank über den Dienstnamen: `server=db;…`
- MQTT-Broker der Testinstanz auf einen freien Port legen, z. B. `ports: ["1884:1883"]` am Backend
- Beta-Releases: Tags mit `beta-backend-…` / `beta-frontend-…` (`prerelease == true`)

> **Achtung:** Eine Testinstanz steuert dieselben Geräte wie die echte Installation, wenn sie gleich eingerichtet
> wird. Dort keine Wallboxen, Akkus oder Heizstäbe aktiv schalten, solange die echte Installation läuft.

## Fehlerbehebung

| Problem | Ursache / Lösung |
|---------|------------------|
| App bleibt auf „Deploying“ | Datenbank noch nicht bereit. Protokoll unter **Apps → solarmanager → Logs** (Container `solarmanager-db`) prüfen. Beim ersten Start kann es 1–2 Minuten dauern. |
| `pull access denied for solarmanager` | `pull_policy: never` fehlt oder das Image wurde nicht gebaut (Schritt 2). |
| `address already in use` | Port 8080, 5080 oder 3306 ist auf dem TrueNAS schon belegt. Prüfen mit `ss -ltnp \| grep -E ':(8080\|5080\|3306\|1883) '`. Port in Caddyfile bzw. YAML ändern. |
| `Access denied for user 'pi'` | Passwort im YAML an drei Stellen nicht gleich. Das Passwort gilt ab dem ersten Start – später geändert, muss es auch in MariaDB geändert werden. |
| Datenbank `ocpp` fehlt | `init.sql` lief nicht, weil `db` beim ersten Start nicht leer war. Nachholen: `docker exec -i solarmanager-db mariadb -uroot -p < /mnt/tank/apps/solarmanager/init.sql` |
| Oberfläche lädt, zeigt aber keine Daten | `wwwroot/config.json` fehlt oder enthält eine falsche `API_URL` (muss `/` sein). |

Weitere Hinweise zu Container-Problemen: [Fehlerbehebung (Docker)](Fehlerbehebung-Docker).

## Datensicherung

- Die Datensicherung in der Oberfläche funktioniert wie bei den anderen Installationen ([Backup & Restore](Backup-Restore)).
- Zusätzlich empfehlenswert: **Periodic Snapshot Task** in TrueNAS für das Dataset `apps/solarmanager`
  (Data Protection → Periodic Snapshot Tasks). Für einen konsistenten Stand der Datenbank ist die
  Datensicherung aus der Oberfläche trotzdem der sicherere Weg.

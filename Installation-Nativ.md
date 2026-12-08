# Native Installation (ohne Docker)

Bei der nativen Installation werden alle Komponenten direkt auf dem System installiert — ohne Docker.

## Voraussetzungen

- Debian / Ubuntu / Raspberry Pi OS
- Internetzugang
- Root-Rechte (`sudo`)
- Ein Benutzer `pi` auf dem System

## Installation starten

```bash
wget https://raw.githubusercontent.com/BBessler/Solarmanager/main/install/setup_solarmanager.sh
chmod +x setup_solarmanager.sh
./setup_solarmanager.sh
```

Das Script fragt drei Dinge ab:

| Eingabe | Standard | Beschreibung |
|---------|----------|-------------|
| Hostname/IP | `solarmanager.local` | Erreichbarkeit im Netzwerk |
| DB-Passwort | `solarmanager` | MariaDB Root-Passwort |
| SSL-Modus | `1` | `1` selbstsigniertes Zertifikat (lokales Netz), `2` Let's Encrypt (nur öffentliche Domain, fragt zusätzlich eine E-Mail-Adresse ab), `3` kein SSL (nur HTTP) |

## Was das Script macht

### 1. Hostname & mDNS (15%)

Bei einem `.local`-Hostname wird Avahi installiert, sodass der Solarmanager per mDNS erreichbar ist.

### 2. Apache, PHP, MariaDB (20%)

Installiert die Basispakete:
- Apache2 mit mod_rewrite, mod_ssl, mod_proxy
- PHP mit MySQL-Unterstützung
- MariaDB Server

### 3. phpMyAdmin (30%)

- Automatische Installation und Konfiguration
- Erreichbar unter `http://hostname/phpmyadmin`

### 4. MariaDB konfigurieren (40–50%)

- Erstellt User `pi` und `root` mit dem gewählten Passwort
- Erstellt Datenbank `solardb`
- Öffnet MariaDB für externe Verbindungen

### 5. Firewall (55%)

Öffnet die benötigten Ports:

| Port | Dienst |
|------|--------|
| 22 | SSH |
| 80 | HTTP Frontend |
| 90 | HTTP Backend-API |
| 443 | HTTPS Frontend |
| 453 | HTTPS Backend-API |
| 3306 | MariaDB |
| 5000 | .NET Backend (intern) |

> **Hinweis:** Port 3306 (MariaDB) wird für das ganze Heimnetz geöffnet. Port 1883 (MQTT) wird **nicht**
> geöffnet, siehe [MQTT](#mqtt-port-1883).

### 6. SSL-Zertifikat (63%)

Je nach gewähltem SSL-Modus:

- **Selbstsigniert** (Standard): Zertifikat 10 Jahre gültig, gespeichert unter `/etc/ssl/solarmanager/`,
  SubjectAltName enthält Hostname und IP-Adresse
- **Let's Encrypt**: Zertifikat per `certbot` für die öffentliche Domain, automatische Verlängerung über `certbot.timer`
- **Kein SSL**: kein Zertifikat, nur HTTP (Ports 80 und 90)

### 7. Apache VirtualHosts (66%)

Richtet vier VirtualHosts ein:

| Port | Funktion |
|------|----------|
| 443 | HTTPS Frontend (DocumentRoot: `/var/www/html`) |
| 453 | HTTPS Backend-API (Proxy auf `localhost:5000`) |
| 80 | HTTP Frontend |
| 90 | HTTP Backend-API (Proxy auf `localhost:5000`) |

### 8. .NET und Python (80%)

- Installiert die ASP.NET Core Runtime, die das Release braucht (derzeit .NET 10), über Microsofts
  `dotnet-install.sh` nach `/opt/dotnet` (Link `/usr/local/bin/dotnet`)
- Installiert Python 3 und die Bibliotheken für BMW- und Hyundai/Kia-Fahrzeuganbindung:
  - `hyundai-kia-connect-api`
  - `bimmer_connected`

### 9. Releases herunterladen (83%)

- Lädt Backend und Frontend von GitHub Releases herunter
- Backend nach `/var/www/html/backend/`
- Frontend nach `/var/www/html/`
- Konfiguriert `config.json` mit der Backend-URL

### 10. Systemd-Service (90%)

Erstellt den Service `solarmanager.service`:

```ini
[Service]
WorkingDirectory=/var/www/html/backend/
ExecStart=dotnet /var/www/html/backend/Solarmanager.dll
User=pi
Environment=ASPNETCORE_URLS="http://*:5000"
```

### 11. Datenbank-Import (optional)

Falls eine Datei `solardb.sql` im aktuellen Verzeichnis liegt, wird gefragt, ob diese importiert werden soll.

## Architektur

```
  Port 80  ──── Apache (HTTP Frontend)
  Port 90  ──── Apache (HTTP Backend-Proxy → :5000)
  Port 443 ──── Apache (HTTPS Frontend)
  Port 453 ──── Apache (HTTPS Backend-Proxy → :5000)
  Port 5000 ─── .NET Backend (Solarmanager.dll)
  Port 3306 ─── MariaDB
  Port 1883 ─── MQTT-Broker des Backends (Firewall: nicht freigegeben)
```

## MQTT (Port 1883)

Das Backend startet einen eigenen MQTT-Broker auf **Port 1883**. Er nimmt PV-Daten über das Topic `PV` entgegen.

- Die Firewall gibt Port 1883 **nicht** frei. Der Broker ist damit nur auf dem Gerät selbst erreichbar.
  Sollen Geräte aus dem Netz ihn nutzen: `sudo ufw allow 1883/tcp`.
- Der Broker verlangt **keine Anmeldung**. Port 1883 nie im Router nach außen freigeben.
- Läuft auf demselben Gerät schon ein anderer MQTT-Broker (z. B. Mosquitto für Home Assistant), belegen beide
  Port 1883 – einer von beiden startet dann nicht.
- Für die Anbindung an Home Assistant nutzt der Solarmanager einen **externen** Broker (Home-Assistant-Anbindung in den Einstellungen),
  nicht den eingebauten.

## Zugriff nach der Installation

| Dienst | URL |
|--------|-----|
| Frontend (HTTP) | `http://solarmanager.local` |
| Frontend (HTTPS) | `https://solarmanager.local` |
| Backend-API (HTTP) | `http://solarmanager.local:90` |
| Backend-API (HTTPS) | `https://solarmanager.local:453` |
| phpMyAdmin | `http://solarmanager.local/phpmyadmin` |

## Nützliche Befehle

```bash
# Backend neu starten
sudo systemctl restart solarmanager.service

# Status prüfen
sudo systemctl status solarmanager.service

# Logs anzeigen
sudo journalctl -u solarmanager.service -f

# Apache neu starten
sudo systemctl restart apache2
```

## Update

Siehe [Update Nativ](Update-Nativ).

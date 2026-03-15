# Installation mit Docker (empfohlen)

Das Setup-Script installiert und konfiguriert automatisch:

- **MariaDB** (nativ auf dem Host)
- **phpMyAdmin** (Apache auf Port 8081)
- **Docker** (falls nicht vorhanden)
- **Solarmanager Backend** (Docker-Container mit .NET 9)
- **Caddy** (Reverse-Proxy mit automatischem HTTPS)
- **Portainer** (Docker-Management UI)

## Unterstützte Distributionen

- Debian / Ubuntu / Raspberry Pi OS
- RHEL / Fedora / CentOS / Rocky / AlmaLinux
- Arch / Manjaro
- openSUSE / SLES

## Voraussetzungen

- Linux-System (Raspberry Pi, VM, Server)
- Internetzugang (für Downloads)
- Root-Rechte (`sudo`)

## Installation starten

```bash
wget https://raw.githubusercontent.com/BBessler/Solarmanager/main/install/setup_docker.sh
chmod +x setup_docker.sh
./setup_docker.sh
```

Das Script fragt zwei Dinge ab:

| Eingabe | Standard | Beschreibung |
|---------|----------|-------------|
| Hostname | `solarmanager.local` | Unter welcher Adresse der Solarmanager erreichbar sein soll |
| DB-Passwort | `solarmanager` | Passwort für den MariaDB-User `pi` |

## Was das Script macht

### 1. Hostname & mDNS

Bei einem `.local`-Hostname wird Avahi (mDNS) installiert und der Hostname gesetzt, sodass der Solarmanager im lokalen Netzwerk unter z.B. `solarmanager.local` erreichbar ist.

### 2. MariaDB

- Installation und Start von MariaDB
- Konfiguration auf `bind-address = 0.0.0.0` (für Docker-Zugriff)
- Erstellt den User `pi` mit dem gewählten Passwort
- Erstellt die Datenbanken `solardb` und `ocpp`

### 3. phpMyAdmin

- Installation von Apache + PHP + phpMyAdmin
- Apache wird auf **Port 8081** konfiguriert (Caddy übernimmt 80/443)
- Erreichbar über `https://hostname/phpmyadmin`

### 4. Docker

- Installation über das offizielle Docker-Script
- IPv6 wird deaktiviert (verhindert Netzwerkprobleme)
- Docker Daemon wird auf IPv4 konfiguriert

> **Wichtig:** Nach der Docker-Installation muss man sich einmal ab- und wieder anmelden, damit Docker ohne `sudo` funktioniert. Danach das Script erneut ausführen.

### 5. Releases herunterladen

- Lädt die neuesten Backend- und Frontend-Releases von GitHub herunter
- Backend wird nach `~/solarmanager/app/` entpackt
- Frontend wird nach `~/solarmanager/app/wwwroot/` entpackt
- `config.json` wird mit der erkannten IP-Adresse konfiguriert

### 6. Container starten

- Baut das Docker-Image (basiert auf `mcr.microsoft.com/dotnet/aspnet:9.0`)
- Startet die Container (Solarmanager, Caddy, Portainer)
- Wartet auf den Health-Check des Backends

## Architektur

```
                    ┌─────────────────────────────────┐
                    │           Docker                 │
  Port 80/443 ──── │  Caddy (Reverse-Proxy + HTTPS)   │
                    │       │                          │
                    │       ├── /            → :8080   │
                    │       └── /phpmyadmin  → :8081   │
                    │                                  │
  Port 8080 ────── │  Solarmanager (.NET Backend)     │
                    │       └── /app (Volume)          │
                    │                                  │
  Port 9443 ────── │  Portainer (Docker-Verwaltung)   │
                    └─────────────────────────────────┘

  Port 8081 ────── Apache + phpMyAdmin (nativ)
  Port 3306 ────── MariaDB (nativ)
```

## Docker-Dateien

| Datei | Beschreibung |
|-------|-------------|
| `docker-compose.yml` | Container-Konfiguration |
| `Dockerfile` | Image-Definition (basierend auf .NET 9 + Python) |
| `Caddyfile` | Reverse-Proxy-Konfiguration |
| `.env` | Umgebungsvariablen (Hostname, IP, DB-Passwort) |

## Zugriff nach der Installation

| Dienst | URL |
|--------|-----|
| Frontend | `https://solarmanager.local` |
| API / Swagger | `https://solarmanager.local/swagger` |
| phpMyAdmin | `https://solarmanager.local/phpmyadmin` |
| Portainer | `https://solarmanager.local:9443` |

> **Hinweis:** Beim ersten Zugriff muss die Browser-Warnung für das Self-Signed-Zertifikat bestätigt werden.

## Nützliche Befehle

```bash
cd ~/solarmanager

# Logs anzeigen
docker compose logs -f

# Container neu starten
docker compose restart

# Container stoppen
docker compose down

# Container starten
docker compose up -d

# Status prüfen
docker compose ps
```

## Update

Siehe [Update Docker](Update-Docker).

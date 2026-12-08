# Update (Nativ)

## Manuelles Update

```bash
wget -O update_solarmanager.sh https://raw.githubusercontent.com/BBessler/Solarmanager/main/install/update_solarmanager.sh
chmod +x update_solarmanager.sh
./update_solarmanager.sh
```

Das Script:
1. Prüft auf neue Versionen (Backend und Frontend)
2. Zeigt installierte vs. verfügbare Version an
3. Fragt nach Bestätigung
4. Lädt die neuen Releases herunter
5. Setzt Dateirechte für den User `pi`
6. Prüft .NET-Installation und installiert bei Bedarf nach
7. Startet den `solarmanager.service` neu
8. Wartet auf den Health-Check

## Automatisches Update (ohne Nachfrage)

```bash
./update_solarmanager.sh --auto
```

## Beta-Versionen installieren

```bash
./update_solarmanager.sh --beta
```

## Bestimmte Version installieren

```bash
./update_solarmanager.sh --backend-version=backend-2026.12.01 --frontend-version=frontend-2026.12.01
```

## Versionen prüfen

```bash
cat /var/www/html/.solarmanager_versions
# Ausgabe:
# INSTALLED_BACKEND="backend-2026.12.01"
# INSTALLED_FRONTEND="frontend-2026.12.01"
```

Wie ein Update ausgegangen ist und ob der Solarmanager läuft, zeigt [Status prüfen (Nativ)](Status-Nativ).

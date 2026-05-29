# Pi500 Homelab

## Projektziel

Aufbau eines Raspberry Pi 500 Homelabs als lokale Lern- und Entwicklungsumgebung für Linux, Docker, Netzwerke, Monitoring, Datenbanken und das spätere Deployment eigener Softwareprojekte.

Das Homelab dient als praktische Plattform, um Anwendungen aus der Umschulung zum Fachinformatiker für Anwendungsentwicklung bereitzustellen, zu testen, zu überwachen und nachvollziehbar zu dokumentieren.

Langfristig soll das Homelab genutzt werden, um eigene Java-Anwendungen mit Datenbankanbindung in einer realistischeren Umgebung zu betreiben.

---

## Aktueller Stand

Das Homelab läuft lokal im Heimnetz auf einem Raspberry Pi 500.

Aktuell eingerichtet sind:

* Raspberry Pi OS Lite im Headless-Betrieb
* SSH-Zugriff vom Mac
* Docker als Container-Plattform
* Portainer als Weboberfläche zur Docker-Verwaltung
* Uptime Kuma als Monitoring-Dienst
* PostgreSQL als Datenbankdienst
* Adminer als Weboberfläche zur Datenbankverwaltung
* Monitoring für Raspberry Pi, Portainer, Adminer und PostgreSQL

Die Dienste sind aktuell nicht über Portfreigaben aus dem Internet erreichbar.

---

## Hardware

* Raspberry Pi 500
* 8 GB RAM
* 128 GB microSD-Karte
* Netzwerkverbindung über LAN/WLAN
* 4K-Monitor für die Ersteinrichtung

---

## Software

* Raspberry Pi OS Lite 64-bit
* SSH
* Git
* Docker
* Portainer
* Uptime Kuma
* PostgreSQL
* Adminer

---

## Dienste und lokale Adressen

| Dienst      | Zweck                                 | Adresse / Zugriff                                    |
| ----------- | ------------------------------------- | ---------------------------------------------------- |
| Portainer   | Docker-Verwaltung per Weboberfläche   | `https://192.168.178.101:9443`                       |
| Uptime Kuma | Monitoring der Homelab-Dienste        | `http://192.168.178.101:3001`                        |
| Adminer     | Weboberfläche zur Datenbankverwaltung | `http://192.168.178.101:8080`                        |
| PostgreSQL  | Datenbankdienst                       | intern im Docker-Netzwerk `homelab-net`, Port `5432` |

PostgreSQL wurde nicht per Host-Port ins Heimnetz veröffentlicht. Der Zugriff erfolgt intern über das Docker-Netzwerk oder über Adminer.

---

## Projektfortschritt

### Phase 1: Basis-Homelab

* [x] Raspberry Pi OS Lite installiert
* [x] SSH vorbereitet
* [x] Netzwerkverbindung hergestellt
* [x] SSH-Verbindung vom Mac erfolgreich getestet
* [x] System aktualisiert
* [x] Headless-Betrieb am Router getestet
* [x] Grundwerkzeuge installiert
* [x] Docker installieren
* [x] Ersten Container starten
* [x] Portainer einrichten

### Phase 2: Monitoring-Grundlage

* [x] Uptime Kuma einrichten
* [x] Portainer-Monitor einrichten
* [x] Raspberry-Pi-Ping-Monitor einrichten
* [x] Update-Hinweis in Uptime Kuma dokumentiert

### Phase 3: Datenbank-Grundlage

* [x] Docker-Netzwerk `homelab-net` eingerichtet
* [x] PostgreSQL-Container eingerichtet
* [x] Adminer-Container eingerichtet
* [x] Anmeldung an PostgreSQL über Adminer erfolgreich getestet
* [x] Testtabelle in PostgreSQL erstellt
* [x] Testdaten eingefügt und erfolgreich abgefragt
* [x] Adminer in Uptime Kuma überwacht
* [x] PostgreSQL intern per TCP-Port-Monitor in Uptime Kuma überwacht
* [x] Keine Portfreigaben in der FRITZ!Box für den Raspberry Pi festgestellt

---

## Verzeichnisstruktur

```text
pi500-homelab/
├── README.md
├── docs/
│   ├── 01-installation.md
│   ├── 02-docker.md
│   ├── 03-portainer.md
│   ├── 04-uptime-kuma.md
│   └── 05-postgresql-adminer.md
└── screenshots/
```

---

## Dokumentation

* Installation und Ersteinrichtung: `docs/01-installation.md`
* Docker-Einrichtung: `docs/02-docker.md`
* Portainer-Einrichtung: `docs/03-portainer.md`
* Monitoring mit Uptime Kuma: `docs/04-uptime-kuma.md`
* PostgreSQL und Adminer: `docs/05-postgresql-adminer.md`

Die Detaildokumentation enthält die jeweiligen Schritte, Befehle, Probleme, Ursachen und Lösungen. Die README dient bewusst nur als Projektübersicht.

---

## Sicherheit

Die eingerichteten Dienste laufen aktuell nur im lokalen Heimnetz.

In der FRITZ!Box wurden keine Portfreigaben für den Raspberry Pi 500 festgestellt. Damit sind Portainer, Uptime Kuma, Adminer und PostgreSQL nicht direkt aus dem Internet erreichbar.

Zusätzlich gilt:

* PostgreSQL wurde nicht über einen Host-Port veröffentlicht.
* PostgreSQL läuft intern im Docker-Netzwerk `homelab-net`.
* Für Portainer, Uptime Kuma, Adminer und PostgreSQL werden eigene Passwörter verwendet.
* Das echte PostgreSQL-Passwort wird nicht in der Dokumentation gespeichert.
* In der Testdatenbank werden keine echten privaten Daten gespeichert.
* Externe Zugänge wie Pi Connect, Tailscale, Cloudflare Tunnel oder VPN werden aktuell nicht genutzt.

---

## Versionsverwaltung

Das Projekt wird lokal mit Git versioniert.

Der erste Commit dokumentiert die abgeschlossene Ersteinrichtung des Raspberry Pi 500 Homelabs inklusive Raspberry Pi OS Lite, SSH, Headless-Betrieb, Docker, erstem Testcontainer und Portainer.

Commit-Nachricht:

```text
Dokumentiere Ersteinrichtung des Pi500 Homelabs mit Docker und Portainer
```

Weitere Projektstände werden als separate Commits dokumentiert.

Vor jedem Commit wird geprüft, ob die README zum aktuellen Projektstand passt.

Prüfpunkte vor einem Commit:

* Softwareliste aktuell?
* Projektfortschritt aktuell?
* Dokumentationsliste aktuell?
* Verzeichnisstruktur aktuell?
* Nächste Schritte realistisch?
* Keine Passwörter oder privaten Daten enthalten?

---

## Nächste Schritte

## Nächste Schritte

* Aktuellen Projektstand lokal mit Git committen
* GitHub-Repository vorbereiten und Projekt veröffentlichen
* Kleine eigene Java-Anwendung als separates Projekt vorbereiten
* Deployment der Java-Anwendung auf dem Pi planen
* Später: Java-Anwendung mit PostgreSQL verbinden und überwachen
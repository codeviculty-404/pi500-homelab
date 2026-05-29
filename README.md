# Pi500 Homelab

## Projektziel

Aufbau eines Raspberry Pi 500 Homelabs als Lern- und Entwicklungsumgebung für Linux, Docker, Netzwerke, Monitoring und das spätere Deployment eigener Softwareprojekte.

Das Homelab dient als praktische Plattform, um Anwendungen aus der Umschulung zum Fachinformatiker für Anwendungsentwicklung bereitzustellen, zu testen, zu überwachen und zu dokumentieren.

## Hardware

* Raspberry Pi 500
* 8 GB RAM
* 128 GB microSD-Karte
* Netzwerkverbindung über LAN/WLAN
* 4K-Monitor für die Ersteinrichtung

## Software

* Raspberry Pi OS Lite 64-bit
* SSH
* Docker
* Portainer
* Uptime Kuma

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

### Phase 2: Monitoring

* [x] Uptime Kuma einrichten
* [x] Portainer-Monitor einrichten
* [x] Raspberry-Pi-Ping-Monitor einrichten

## Verzeichnisstruktur

```text
pi500-homelab/
├── README.md
├── docs/
│   ├── 01-installation.md
│   ├── 02-docker.md
│   ├── 03-portainer.md
│   └── 04-uptime-kuma.md
└── screenshots/
```

## Dokumentation

* Installation und Ersteinrichtung: `docs/01-installation.md`
* Docker-Einrichtung: `docs/02-docker.md`
* Portainer-Einrichtung: `docs/03-portainer.md`
* Monitoring mit Uptime Kuma: `docs/04-uptime-kuma.md`

## Versionsverwaltung

Das Projekt wird lokal mit Git versioniert.

Der erste Commit dokumentiert die abgeschlossene Ersteinrichtung des Raspberry Pi 500 Homelabs inklusive Raspberry Pi OS Lite, SSH, Headless-Betrieb, Docker, erstem Testcontainer und Portainer.

Commit-Nachricht:

```text
Dokumentiere Ersteinrichtung des Pi500 Homelabs mit Docker und Portainer
```

Der Arbeitsstand wurde mit folgendem Befehl geprüft:

```bash
git status
```

Eine saubere Ausgabe wie

```text
nothing to commit, working tree clean
```

zeigt an, dass alle aktuellen Änderungen lokal in Git gespeichert wurden.

## Nächste Schritte

* GitHub-Repository vorbereiten
* Screenshots sinnvoll in die Dokumentation einbinden
* Datenbank-Container planen
* Später: eigene Java-Anwendung deployen

```
```

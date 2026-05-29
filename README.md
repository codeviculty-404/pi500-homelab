# Pi500 Homelab

## Projektziel

Aufbau eines Raspberry Pi 500 Homelabs als Lern- und Entwicklungsumgebung für Linux, Docker, Netzwerke und das spätere Deployment eigener Softwareprojekte.

Das Homelab dient als praktische Plattform, um Anwendungen aus der Umschulung zum Fachinformatiker für Anwendungsentwicklung bereitzustellen, zu testen und zu dokumentieren.

## Hardware

* Raspberry Pi 500
* 8 GB RAM
* 128 GB microSD-Karte
* WLAN-Verbindung
* 4K-Monitor für die Ersteinrichtung

## Software

* Raspberry Pi OS Lite 64-bit
* SSH
* Docker (geplant)
* Portainer (geplant)

## Projektfortschritt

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


## Verzeichnisstruktur

```text
pi500-homelab/
├── README.md
├── docs/
│   ├── 01-installation.md
│   ├── 02-docker.md
│   ├── 03-portainer.md
│   └── 04-deployment.md
└── screenshots/
```

## Dokumentation

* Installation und Ersteinrichtung: `docs/01-installation.md`
* Docker-Einrichtung: `docs/02-docker.md`
* Portainer-Einrichtung: `docs/03-portainer.md`
* Deployment eigener Anwendungen: `docs/04-deployment.md`

## Versionsverwaltung

Das Projekt wird lokal mit Git versioniert.

Der erste Commit dokumentiert die abgeschlossene Ersteinrichtung des Raspberry Pi 500 Homelabs inklusive Raspberry Pi OS Lite, SSH, Headless-Betrieb, Docker, erstem Testcontainer und Portainer.

Commit-Nachricht:

```text
Dokumentiere Ersteinrichtung des Pi500 Homelabs mit Docker und Portainer
```

Der aktuelle Arbeitsstand wurde mit folgendem Befehl geprüft:

```bash
git status
```

Die Ausgabe

```text
nothing to commit, working tree clean
```

bestätigt, dass alle aktuellen Änderungen lokal in Git gespeichert wurden.

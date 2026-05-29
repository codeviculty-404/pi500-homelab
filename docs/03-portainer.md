# Portainer einrichten

## Ziel

Portainer soll als Weboberfläche für Docker eingerichtet werden, damit Container, Images, Volumes und Netzwerke komfortabel über den Browser verwaltet werden können.

---

## Durchführung

Zuerst wurde ein Docker-Volume für die Portainer-Daten erstellt:

```bash
docker volume create portainer_data
```

Danach wurde Portainer als Docker-Container gestartet:

```bash
docker run -d \
  -p 9443:9443 \
  --name portainer \
  --restart=always \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data \
  portainer/portainer-ce:lts
```

Portainer wurde anschließend im Browser über die IP-Adresse des Raspberry Pi geöffnet:

```text
https://192.168.x.x:9443
```

---

## Hinweis zur Zertifikatswarnung

Beim ersten Öffnen zeigte Firefox eine Sicherheitswarnung an.

Grund dafür ist, dass Portainer lokal mit HTTPS läuft, aber kein offiziell signiertes Zertifikat verwendet. Da der Zugriff ausschließlich im Heimnetz über die lokale IP-Adresse erfolgt, wurde die Ausnahme akzeptiert.

---

## Ergebnis

Portainer wurde erfolgreich eingerichtet.

Das Dashboard zeigt die lokale Docker-Umgebung `local` als aktiv an. Die Umgebung wird über den Docker-Socket verwaltet:

```text
/var/run/docker.sock
```

Zum Zeitpunkt der Einrichtung wurden angezeigt:

* Umgebung: `local`
* Status: `Up`
* Docker Standalone
* 2 Container
* 2 Images
* 1 Volume
* 4 CPU
* ca. 8,5 GB RAM

Damit ist die Docker-Verwaltung über eine Weboberfläche möglich.

---

## Screenshot

Der folgende Screenshot zeigt das Portainer-Dashboard nach erfolgreicher Einrichtung. Die lokale Docker-Umgebung wird als aktiv angezeigt.

![Portainer Dashboard](../screenshots/03-portainer-dashboard.png)


## Erkenntnisse

* Portainer läuft selbst als Docker-Container.
* Das Volume `portainer_data` speichert die Portainer-Konfiguration dauerhaft.
* Über `/var/run/docker.sock` kann Portainer die lokale Docker-Umgebung verwalten.
* Der Zugriff erfolgt im Heimnetz über Port `9443`.
* Eine Browser-Warnung kann bei lokalem HTTPS ohne offizielles Zertifikat normal sein.

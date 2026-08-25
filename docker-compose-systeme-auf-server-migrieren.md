# Docker-Compose-Systeme auf einen Server übertragen

Diese Anleitung beschreibt, wie zwei bereits laufende Docker-Compose-Systeme auf einen anderen Server übertragen werden.

Ein Compose-System besteht normalerweise aus mehreren Containern und damit aus mehreren Images. Deshalb wird nicht ein einzelnes Image erzeugt, sondern pro System ein Übertragungspaket aus:

- allen benötigten Docker-Images,
- der Compose-Datei,
- den Umgebungs- und Konfigurationsdateien,
- den persistenten Daten aus Docker-Volumes und Bind-Mounts.

> **Wichtig:** Docker-Images enthalten keine Daten aus eingebundenen Volumes. Datenbanken, n8n-Daten, Qdrant-Daten und andere persistente Inhalte müssen separat gesichert werden.

## Voraussetzungen

- Docker und Docker Compose sind auf dem bisherigen Rechner und dem Zielserver installiert.
- Beide Rechner verwenden eine kompatible Prozessorarchitektur, beispielsweise `linux/amd64`.
- Es besteht SSH-Zugriff auf den Zielserver.
- Alle folgenden Befehle werden in einer Linux-Shell beziehungsweise unter WSL ausgeführt.

Die Docker-Architektur lässt sich auf beiden Rechnern so prüfen:

```bash
docker info --format '{{.OSType}}/{{.Architecture}}'
```

Bei unterschiedlichen Architekturen, beispielsweise `amd64` und `arm64`, müssen die selbst erstellten Images für die Zielarchitektur neu gebaut werden.

## 1. Compose-Projekte ermitteln

Alle laufenden Compose-Projekte anzeigen:

```bash
docker compose ls
```

Die Ausgabe enthält unter anderem:

- den Projektnamen,
- den Status,
- den Pfad zur Compose-Datei.

In den folgenden Beispielen heißen die beiden Projekte `system1` und `system2`. Diese Namen müssen durch die tatsächlichen Projektnamen ersetzt werden.

## 2. System 1 vorbereiten

In den Projektordner wechseln:

```bash
cd /pfad/zu/system1
```

Container und verwendete Images kontrollieren:

```bash
docker compose ps
docker compose config --images
```

Einen Übertragungsordner außerhalb des Projektordners anlegen:

```bash
mkdir -p ../system1-transfer/volumes
```

## 3. Images von System 1 exportieren

Die verwendeten Image-Namen speichern:

```bash
docker compose config --images | sort -u > ../system1-transfer/images.txt
```

Alle Images in ein komprimiertes Archiv exportieren:

```bash
docker save $(cat ../system1-transfer/images.txt) \
  | gzip > ../system1-transfer/images.tar.gz
```

Das Archiv `images.tar.gz` kann mehrere Images enthalten. Es ist das Image-Paket für das gesamte Compose-System.

## 4. Compose- und Konfigurationsdateien kopieren

Wenn die Compose-Datei `compose.yaml` heißt:

```bash
cp compose.yaml ../system1-transfer/
```

Wenn sie stattdessen `docker-compose.yml` heißt:

```bash
cp docker-compose.yml ../system1-transfer/
```

Eine vorhandene `.env`-Datei ebenfalls kopieren:

```bash
cp .env ../system1-transfer/
```

Zusätzlich müssen alle Dateien und Ordner kopiert werden, die über relative Bind-Mounts eingebunden sind. Beispiel aus einer Compose-Datei:

```yaml
services:
  app:
    volumes:
      - ./config:/app/config
```

In diesem Beispiel muss der Ordner `config` mitgenommen werden:

```bash
cp -r config ../system1-transfer/
```

Dasselbe gilt beispielsweise für Zertifikate, Skripte, Vorlagen und lokal eingebundene Anwendungsdateien.

> **Sicherheit:** Die `.env`-Datei kann Passwörter, API-Schlüssel und andere Zugangsdaten enthalten. Das Übertragungspaket darf deshalb nicht öffentlich abgelegt werden.

## 5. Docker-Volumes von System 1 ermitteln

Die zu `system1` gehörenden Volumes anzeigen:

```bash
docker volume ls \
  --filter label=com.docker.compose.project=system1
```

Eine mögliche Ausgabe sieht so aus:

```text
system1_postgres_data
system1_qdrant_data
system1_n8n_data
```

Alle Mounts der laufenden Compose-Container lassen sich zusätzlich so kontrollieren:

```bash
docker compose ps -q | xargs -r docker inspect \
  --format '{{.Name}}{{range .Mounts}}{{println "  " .Type .Name .Source "->" .Destination}}{{end}}'
```

Dabei gilt:

- `volume`: als Docker-Volume sichern,
- `bind`: den angegebenen Ordner oder die angegebene Datei vom Host kopieren.

## 6. System stoppen und Volumes sichern

Für eine konsistente Sicherung sollte das System gestoppt werden:

```bash
docker compose stop
```

### Beispiel: PostgreSQL-Volume sichern

```bash
docker run --rm \
  -v system1_postgres_data:/data:ro \
  -v "$(pwd)/../system1-transfer/volumes:/backup" \
  alpine \
  tar czf /backup/system1_postgres_data.tar.gz -C /data .
```

### Beispiel: Qdrant-Volume sichern

```bash
docker run --rm \
  -v system1_qdrant_data:/data:ro \
  -v "$(pwd)/../system1-transfer/volumes:/backup" \
  alpine \
  tar czf /backup/system1_qdrant_data.tar.gz -C /data .
```

### Beispiel: n8n-Volume sichern

```bash
docker run --rm \
  -v system1_n8n_data:/data:ro \
  -v "$(pwd)/../system1-transfer/volumes:/backup" \
  alpine \
  tar czf /backup/system1_n8n_data.tar.gz -C /data .
```

Der Befehl muss für jedes benannte Volume mit dem jeweils tatsächlichen Volume-Namen wiederholt werden.

Anschließend kann das lokale System wieder gestartet werden:

```bash
docker compose start
```

> Für Datenbanken ist ein zusätzlicher logischer Datenbank-Dump, beispielsweise mit `pg_dump`, empfehlenswert. Er erleichtert die Wiederherstellung, falls sich Datenbankversion oder Prozessorarchitektur unterscheiden.

## 7. System 2 sichern

Für das zweite Compose-System werden die Schritte 2 bis 6 wiederholt. Dabei werden beispielsweise diese Namen verwendet:

```text
Projektname:       system2
Übertragungsordner: system2-transfer
Image-Archiv:      system2-transfer/images.tar.gz
```

Nach Abschluss sollten zwei getrennte Übertragungsordner vorhanden sein:

```text
system1-transfer/
system2-transfer/
```

## 8. Übertragungspakete auf den Server kopieren

Beispiel mit `scp`:

```bash
scp -r ../system1-transfer benutzer@server:/opt/
scp -r ../system2-transfer benutzer@server:/opt/
```

Dabei werden `benutzer` und `server` durch den tatsächlichen SSH-Benutzer und den Hostnamen beziehungsweise die IP-Adresse ersetzt.

## 9. Images auf dem Server laden

Auf dem Zielserver anmelden:

```bash
ssh benutzer@server
```

In den Übertragungsordner von System 1 wechseln:

```bash
cd /opt/system1-transfer
```

Alle Images laden:

```bash
docker load -i images.tar.gz
```

Kontrollieren, ob die Images vorhanden sind:

```bash
docker images
```

## 10. Container, Netzwerk und leere Volumes erstellen

Damit Docker Compose dieselben Volume-Namen wie auf dem bisherigen Rechner verwendet, wird der ursprüngliche Projektname ausdrücklich angegeben:

```bash
docker compose -p system1 create --no-build
```

Die neu erstellten Volumes kontrollieren:

```bash
docker volume ls \
  --filter label=com.docker.compose.project=system1
```

Die Container wurden dabei nur erstellt, aber noch nicht gestartet.

## 11. Volumes auf dem Server wiederherstellen

### PostgreSQL wiederherstellen

```bash
docker run --rm \
  -v system1_postgres_data:/data \
  -v "$(pwd)/volumes:/backup:ro" \
  alpine \
  tar xzf /backup/system1_postgres_data.tar.gz -C /data
```

### Qdrant wiederherstellen

```bash
docker run --rm \
  -v system1_qdrant_data:/data \
  -v "$(pwd)/volumes:/backup:ro" \
  alpine \
  tar xzf /backup/system1_qdrant_data.tar.gz -C /data
```

### n8n wiederherstellen

```bash
docker run --rm \
  -v system1_n8n_data:/data \
  -v "$(pwd)/volumes:/backup:ro" \
  alpine \
  tar xzf /backup/system1_n8n_data.tar.gz -C /data
```

Die tatsächlichen Volume-Namen müssen mit der Ausgabe von `docker volume ls` übereinstimmen.

## 12. System starten und überprüfen

System 1 starten, ohne Images neu zu bauen:

```bash
docker compose -p system1 up -d --no-build
```

Status kontrollieren:

```bash
docker compose -p system1 ps
```

Die letzten Protokolle anzeigen:

```bash
docker compose -p system1 logs --tail=100
```

Bei Bedarf die Protokolle kontinuierlich verfolgen:

```bash
docker compose -p system1 logs -f
```

Anschließend werden die Schritte 9 bis 12 für `system2` wiederholt.

## 13. Abschließende Prüfung

Für jedes System sollte geprüft werden:

- Sind alle Container gestartet und als `healthy` beziehungsweise `running` markiert?
- Sind alle benötigten Ports erreichbar?
- Kann sich die Anwendung mit PostgreSQL verbinden?
- Sind n8n-Workflows, Anmeldedaten und Einstellungen vorhanden?
- Sind Qdrant-Collections und gespeicherte Daten vorhanden?
- Funktionieren Reverse Proxy, Domains und TLS-Zertifikate?
- Stimmen Pfade, Dateiberechtigungen und Besitzer auf dem Zielserver?
- Sind Firewall-Regeln und DNS-Einträge korrekt eingerichtet?

## Kurzfassung

Auf dem bisherigen Rechner:

```bash
cd /pfad/zu/system1
mkdir -p ../system1-transfer/volumes
docker compose config --images | sort -u > ../system1-transfer/images.txt
docker save $(cat ../system1-transfer/images.txt) | gzip > ../system1-transfer/images.tar.gz
docker compose stop
# Danach jedes Volume separat sichern.
docker compose start
```

Auf dem Zielserver:

```bash
cd /opt/system1-transfer
docker load -i images.tar.gz
docker compose -p system1 create --no-build
# Danach jedes Volume wiederherstellen.
docker compose -p system1 up -d --no-build
docker compose -p system1 ps
```

## Offizielle Docker-Dokumentation

- [Docker Compose CLI](https://docs.docker.com/reference/cli/docker/compose/)
- [`docker image save`](https://docs.docker.com/reference/cli/docker/image/save/)
- [`docker image load`](https://docs.docker.com/reference/cli/docker/image/load/)
- [Docker-Volumes](https://docs.docker.com/engine/storage/volumes/)
- [Umgebungsvariablen in Docker Compose](https://docs.docker.com/compose/how-tos/environment-variables/)

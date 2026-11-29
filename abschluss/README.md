# Abschlussaufgabe: 3-Tier-Stack mit Docker Compose

Dieser Stack besteht aus drei Containern: einem Nginx als Reverse Proxy, einem Backend in Go und einer Redis-Datenbank mit persistentem Volume.

## Dockerfile

Das Backend wird mit einem Multi-Stage-Dockerfile gebaut. In der ersten Stage (`golang:1.22-alpine`) wird das Programm kompiliert, in der zweiten (`alpine:latest`) liegt nur die fertige Datei. Der Compiler steckt also nicht im finalen Image. Das Programm läuft als eigener User (`geil`), nicht als root.

## Netze

| Container | Netz |
|---|---|
| `proxy` | `frontend-net` |
| `backend` | `frontend-net` und `backend-net` |
| `db` | `backend-net` |

Das Backend steht in beiden Netzen und verbindet sie. Proxy und Datenbank teilen kein Netz, der Proxy kann die Datenbank deshalb nicht erreichen (`ping db` im Proxy-Container: `bad address`). Nur der Proxy veröffentlicht einen Port (`8085`), Backend und Datenbank haben kein `ports:`.

## Start

```bash
docker compose up -d --build
curl localhost:8085
```

Erwartete Antwort: `Backend OK`.

Das Backend gibt nur diesen Text zurück. Die Datenbank ist für das Backend erreichbar, wird im Code aber nicht abgefragt. Das Redis-Volume `redisdaten` sorgt dafür, dass gespeicherte Werte einen Neustart (`down` und `up`) überstehen. Mit `down -v` wird das Volume gelöscht.

# PancakeSlicer mit MakerWorld-Anmeldung

Dieser Fork baut das offizielle Image `zimengxiong/pancakeslicer` mit einer kleinen Änderung am Server nach:
„Import from URL…“ lädt MakerWorld-Modelle mit einem gespeicherten Bambu-Konto. Ohne Anmeldung verhält sich alles wie im Original.

- `makerworld.patch`: die Änderung am Quellcode
- `Dockerfile`: tauscht im offiziellen Image nur das Server-Programm aus
- `.github/workflows/makerworld-image.yml`: schaut alle 6 Stunden nach einer neuen offiziellen Version, baut dann das Image neu und gleicht den Fork ab

Image: `ghcr.io/analogenby/pancakeslicer:latest` (nur x86-64)

```
docker exec -it pancakeslicer pancakeslicer makerworld login
docker exec pancakeslicer pancakeslicer makerworld status
docker exec pancakeslicer pancakeslicer makerworld logout
```

Gespeichert wird nur der Zugangsschlüssel, in `/data/library/makerworld/session.json`. Diese Datei gehört nie in dieses Repo.

MakerWorld untersagt in seinen Nutzungsbedingungen automatische Zugriffe. Die Nutzung geschieht auf eigenes Risiko. Kein Projekt von Bambu Lab oder MakerWorld.

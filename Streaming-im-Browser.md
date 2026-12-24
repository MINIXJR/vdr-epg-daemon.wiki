# Streaming im Browser

Aufnahmen und Live-TV laufen direkt im Browser, auch auf iPhone und iPad. Der epgd-Rechner wandelt das Video dafür mit ffmpeg um.

- **Aufnahmen:** *Im Browser abspielen* in der Detailansicht
- **Live-TV:** *Live* bei laufenden Sendungen, mit bis zu 30 Minuten Zurückspulen. Das Bild läuft etwa 6 bis 15 Sekunden hinterher.

Beides braucht das Recht *Aufnahmen lesen*.

## Voraussetzungen

- **ffmpeg** mit ffprobe auf dem epgd-Rechner
- **Aufnahmen:** Das Videoverzeichnis des VDR ist auf dem epgd-Rechner erreichbar, lokal oder per NFS.
- **Live-TV:** Auf einem VDR läuft **streamdev-server** mit eingeschaltetem HTTP-Server (Port 3000), und der epgd-Rechner ist in `streamdevhosts.conf` freigegeben.

Der HTTP-Server lässt sich im Plugin-Setup am OSD einschalten oder, bei gestopptem VDR, in der `setup.conf`:

```
streamdev-server.StartHTTPServer = 1
```

## Einstellungen

*Einstellungen → System*:

| Einstellung | Standard | Bedeutung |
|---|---|---|
| Stream-URL von streamdev-server | automatisch | z. B. `http://vdr:3000/TS/`. Die Kanal-ID wird angehängt oder ersetzt `{channelid}`. Leer gespeichert = Live-TV aus |
| Browser-Streams umkodieren mit | auto | GPU (VAAPI), wenn ein Test klappt, sonst CPU (x264) |
| x264-Preset | veryfast | schneller = weniger CPU, höhere Bitrate |
| Browser-Streams verkleinern auf | keine | kleinere Bildhöhe spart CPU und Bandbreite |

Solange die Stream-URL nie gespeichert wurde, sucht epghttpd selbst einen verbundenen VDR mit offenem Port 3000.

## Kopieren oder umkodieren

| Material | Behandlung |
|---|---|
| H.264 progressiv mit IDR-Frames, z. B. ZDF HD | wird kopiert, kaum CPU-Last |
| 1080i, MPEG-2, Sender ohne IDR-Frames wie Das Erste HD | wird umkodiert |
| UHD (H.265) | nicht unterstützt |

Ein 1080i-Stream braucht mit VAAPI wenige Prozent eines CPU-Kerns, mit x264 ein bis zwei Kerne. Für Intel-Grafik ist der Treiber `intel-media-va-driver` oder bei älteren CPUs `i965-va-driver` nötig.

## Grenzen

- Jeder Live-Stream belegt einen Tuner. Braucht VDR ihn für eine Aufnahme, endet der Stream.
- Höchstens vier Streams laufen gleichzeitig, ein weiterer beendet den ältesten.

---
◀ [[Aufnahmen]] | [[Home]] | [[Zentrale Kanalliste]] ▶

# scraper2vdr

epgd sucht zu Sendungen und Aufnahmen Serien- und Filmdaten bei thetvdb.com und themoviedb.org. Das Plugin scraper2vdr holt sie aus der Datenbank, legt die Bilder lokal ab und stellt alles anderen Plugins bereit, vor allem Skins. Ohne einen Skin, der diese Daten nutzt, wird es nicht gebraucht.

Im WebIf erscheinen die Daten auch ohne dieses Plugin.

## Einrichten

Im OSD unter *Einstellungen → Plugins → scraper2vdr* den Zugang zur Datenbank eintragen, wie bei [[epg2vdr]]. Dort lassen sich auch Größe und Zuschnitt der Poster festlegen.

Startoptionen des Plugins:

| Option | Bedeutung |
|---|---|
| `-i <Ordner>` | Ablage der Bilder |
| `-m client` | EPG und Aufnahmen |
| `-m headless` | nur Aufnahmen, für VDRs ohne Fernseher |

## SVDRP-Befehle

```bash
svdrpsend PLUG scraper2vdr <Befehl>
```

| Befehl | Wirkung |
|---|---|
| `UPDT` | Daten aus der Datenbank aktualisieren |
| `UPDR` | Aufnahmen in der Datenbank prüfen |
| `SCVD` | neue Aufnahmen im Videoverzeichnis suchen |
| `SCSI` | neue oder geänderte `scrapinfo`-Dateien suchen |
| `CRDB` | Aufnahmen in der Datenbank aufräumen |

**Vorsicht bei `CRDB`:** Es löscht Einträge von Aufnahmen, die VDR gerade nicht kennt. Vorher müssen alle Netzlaufwerke eingebunden sein.

## Falsche Zuordnung korrigieren

Wurde eine Aufnahme falsch erkannt, hilft eine Datei `scrapinfo` im Ordner der Aufnahme.

Film, mit der ID von themoviedb.org:

```
movie
id = <Film-ID>
```

Serie, mit den IDs von thetvdb.com. `episode` darf leer bleiben:

```
series
id = <Serien-ID>
episode = <Episoden-ID>
```

Für eine ganze Serie genügt eine Datei zwei Ebenen über dem `.rec`-Ordner, bei `/video/Serie/Folge/<Datum>.rec/` also in `/video/Serie/`. Danach `SCSI` aufrufen, bei geänderten Dateien geschieht das nicht von selbst.

## Gemeinsame Aufnahmeordner **[Fork/MINIXJR]**

Mit der Einstellung *automatisch* in epg2vdr gibt es je Aufnahme auf dem NAS nur einen Eintrag. Das Original lädt dann auf den übrigen VDRs keine Seriendaten für Aufnahmen, deren Serie nicht auch im EPG steht. Mein Fork berücksichtigt gemeinsame Einträge, siehe [[Gemeinsame Aufnahmeordner]].

---
◀ [[epg2vdr]] | [[Home]] | [[Timerkonflikte]] ▶

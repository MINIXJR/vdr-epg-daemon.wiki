# Zentrale Kanalliste

Die Kanäle und Gruppen aller VDRs lassen sich im WebIf an einer Stelle pflegen. epg2vdr überträgt sie auf die VDRs. Die `channels.conf` muss dann nicht mehr auf jedem VDR bearbeitet werden.

Voraussetzung: epg2vdr ab 1.2.29 auf allen VDRs.

## Schritt für Schritt

1. ***Einstellungen → Kanäle* öffnen.** Beim ersten Mal wird die Liste vom Master-VDR geholt. An den VDRs ändert sich dadurch nichts.
2. **Liste bearbeiten.** Kanäle und ganze Gruppen lassen sich ziehen, Gruppen anlegen, umbenennen und auflösen.
3. **Speichern.** Erst damit wird die Liste freigegeben.
4. **Je VDR einschalten**, was er übernehmen soll: *Einstellungen → VDRs*. Ohne diesen Schritt passiert nichts.

Ab dem ersten Speichern ist die Liste in der Datenbank das Original.

## Was ein VDR übernimmt

| Schalter | Wirkung |
|---|---|
| Fehlende Kanäle anlegen und vorhandene aktualisieren | nur Kanäle, deren Quelle der VDR empfangen kann. Daten, die VDR selbst pflegt, bleiben unberührt |
| Kanäle nach der zentralen Kanalliste sortieren | übernimmt Reihenfolge und Gruppen. Übrige Kanäle kommen ans Ende in die Gruppe *Lokal* |
| Kanäle löschen, die nicht in der zentralen Kanalliste stehen | nur aus Quellen, die in der Liste vorkommen. Benutzte Kanäle bleiben, bis sie frei sind |

Die Schalter erscheinen erst, wenn eine Liste gespeichert ist und der VDR mit passendem epg2vdr verbunden war. Ein laufender VDR übernimmt Änderungen spätestens nach 5 Minuten, ein ausgeschalteter beim nächsten Start. Ausschalten macht nichts rückgängig.

**Schutz vor Unfällen:** Wäre mehr als ein Viertel der Kanäle betroffen, löscht der VDR nichts, bis es im WebIf mit *Trotzdem löschen* bestätigt wird. Vor jeder Änderung sichert er die alte Liste neben der `channels.conf` als `channels.conf.epg2vdr.bak`, die vorletzte als `.bak.1`.

## Neue Kanäle

*channelpedia …* importiert neue Kanäle und geänderte Empfangsdaten von [channelpedia](https://channelpedia.yavdr.com). Ohne andere Auswahl kommen neue Kanäle in die Gruppe *Neu*. Im Dialog lassen sich stattdessen die Gruppen von channelpedia oder eine eigene Gruppe wählen. EPG von epgd bekommen sie erst, wenn ihnen eine EPG-Quelle zugeordnet ist, siehe [[Senderzuordnung und EPG-Merge]].

## Hinweis

VDR sollte selbst keine Kanäle anlegen. In den VDR-Einstellungen steht *Kanäle aktualisieren* dafür höchstens auf *Namen und PIDs*. Sonst landen die neuen Kanäle beim Sortieren in der Gruppe *Lokal*.

---
◀ [[Streaming im Browser]] | [[Home]] | [[Einstellungen im WebIf]] ▶

# Aufnahmen

Die Seite *Aufnahmen* zeigt die Aufnahmen aller VDRs, aufgebaut wie ein Dateibrowser.

- **Suche** ab zwei Zeichen in allen Ordnern. Mehrere Wörter müssen alle vorkommen.
- **Klick auf eine Aufnahme** öffnet die Detailansicht mit *Abspielen* (auf dem VDR), *Im Browser abspielen*, *Umbenennen/Verschieben* und *Löschen*.
- **Auswählen** erlaubt, mehrere Aufnahmen auf einmal zu verschieben oder zu löschen.
- **neu laden** fordert alle VDRs auf, ihre Verzeichnisse neu einzulesen.

Beim Umbenennen trennt `/` die Ordner, fehlende werden angelegt. Ausgeführt wird es vom VDR. Bis dahin ist die Aufnahme ausgegraut.

Eine Zahl mit Warnzeichen nennt die Fehlerstellen in der Sendung. **[Fork/MINIXJR]** Siehe [[Fehlerstellen in Aufnahmen]].

## Mehrere VDRs und NAS

Ohne weitere Einstellung gilt das ganze Videoverzeichnis als mit den anderen VDRs geteilt. Je VDR lässt sich das in epg2vdr unter *Zentrale Aufnahmeablage (NAS)* ändern.

Liegen Aufnahmen teils lokal und teils auf einem gemeinsamen NAS, passt *automatisch* besser. **[Fork/MINIXJR]** Siehe [[Gemeinsame Aufnahmeordner]].

Tauchen Aufnahmen auf einem gemeinsamen NAS abwechselnd auf und verschwinden wieder, verwenden die VDRs unterschiedliche Optionen (`--vfat`, `--dirnames`) oder Zeichensätze. Beides muss überall gleich sein.

## Wann gilt eine Aufnahme als vollständig?

Am Ende vergleicht epg2vdr die aufgenommene Länge mit der Länge des Timers. Liegt sie unter dem Grenzwert, gilt die Aufnahme als fehlgeschlagen, und Suchtimer können die Sendung erneut aufnehmen.

| Einstellung (*Einstellungen → System*) | Standard |
|---|---|
| Aufnahme gilt als vollständig ab (%) | 98 |
| Aufnahme mit VPS gilt als vollständig ab (%) | 90 |
| Länge auch bei verspätet gestarteten manuellen Timern ab Timerbeginn prüfen | an |

Eine durch das Beenden oder einen Absturz von VDR unterbrochene Aufnahme gilt immer als fehlgeschlagen, auch wenn die Länge reicht. **[Fork/MINIXJR]** War die nötige Länge schon vor der Unterbrechung erreicht und die Aufnahme als fertig eingetragen, bleibt es dabei.

Empfangsstörungen beeinflussen diese Bewertung nicht, solange die Länge stimmt.

---
◀ [[Timer und Suchtimer]] | [[Home]] | [[Streaming im Browser]] ▶

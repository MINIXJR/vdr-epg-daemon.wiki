# epgd, epg2vdr und scraper2vdr

Elektronischer Programmführer, Timer und Aufnahmen für einen oder mehrere [VDRs](https://www.tvdr.de/) (Video Disk Recorder), gemeinsam verwaltet in einer Datenbank und bedienbar über eine Weboberfläche.

Die Programme stammen von horchi (Jörg Wendel) und anderen und werden [dort](https://github.com/horchi/) weiter gepflegt. Ich entwickle sie in eigenen Forks für meinen Bedarf weiter: mehrere VDRs mit wenigen Tunern und einem gemeinsamen NAS (nur zeitweise eingeschaltet). Dieses Wiki beschreibt den Funktionsumfang meiner Forks inkl. des Originals und zeigt Unterschiede auf.

| Programm | Aufgabe | mein Fork | Original |
|---|---|---|---|
| epgd | EPG laden und aufbereiten, Suchtimer ausführen | [vdr-epg-daemon](https://github.com/MINIXJR/vdr-epg-daemon) | [horchi](https://github.com/horchi/vdr-epg-daemon) |
| epghttpd | Weboberfläche (WebIf) | im selben Repository | |
| epg2vdr | Plugin auf jedem VDR: EPG, Timer, Aufnahmen | [vdr-plugin-epg2vdr](https://github.com/MINIXJR/vdr-plugin-epg2vdr) | [horchi](https://github.com/horchi/vdr-plugin-epg2vdr) |
| scraper2vdr | Plugin: Bilder, Serien- und Filmdaten für Skins | [scraper2vdr](https://github.com/MINIXJR/scraper2vdr) | [horchi](https://github.com/horchi/scraper2vdr) |

## Kennzeichnung: [Fork/MINIXJR]

> **[Fork/MINIXJR]** markiert alles, was es **nur in meinen Forks** gibt. Was nicht markiert ist, stammt aus dem Original und funktioniert dort genauso.

- Seiten, die nur eine Fork-Funktion beschreiben, beginnen mit einem Hinweis.
- Auf allen anderen Seiten steht **[Fork/MINIXJR]** direkt an der Zeile oder Überschrift.
- Die vollständige Liste steht unter [[Unterschiede zum Original]].

## Aufbau

```
EPG-Anbieter → epgd → MariaDB ← epg2vdr (auf jedem VDR)
                         ↑
                     epghttpd → Browser
```

Alle Programme arbeiten mit derselben Datenbank. epgd und epghttpd laufen nur auf einem Rechner, epg2vdr auf jedem VDR.

## Wiki-Inhalt

**Einrichten**

- [[Installation]] — Branches, Reihenfolge beim Update, passende Versionen
- [[Ersteinrichtung]] — von der leeren Datenbank bis zum ersten EPG auf dem VDR
- [[epgd-Konfiguration]] — alle Parameter der Konfigurationsdatei
- [[Senderzuordnung und EPG-Merge]] — `channelmap.conf` und das Zusammenführen von DVB- und Anbieter-EPG

**Weboberfläche**

- [[Weboberfläche]] — Seiten, Tastatur, Benutzer und Rechte
- [[Timer und Suchtimer]] — Timer, Suche, Suchtimer, Auftragshistorie, Dateinamen
- [[Aufnahmen]] — Aufnahmen aller VDRs verwalten
- [[Streaming im Browser]] — Aufnahmen und Live-TV im Browser
- [[Zentrale Kanalliste]] — Kanäle aller VDRs an einer Stelle pflegen
- [[Einstellungen im WebIf]] — Profil und System im Überblick

**Plugins**

- [[epg2vdr]] — Einstellungen, VDR-OSD-Menü, SVDRP-Befehle
- [[scraper2vdr]] — Bilder, Serien- und Filmdaten

**Nur in meinen Forks [Fork/MINIXJR]**

- [[Timerkonflikte]] — anhand der tatsächlichen Tuner erkennen, anzeigen und lösen
- [[Timer automatisch verteilen]] — Timer ohne festen VDR möglichst ohne Konflikt auf die VDRs legen
- [[Gemeinsame Aufnahmeordner]] — Aufnahmen auf dem NAS stehen nur einmal in der Liste
- [[Fehlerstellen in Aufnahmen]] — wo der Empfang gestört war und ob es die Sendung betrifft
- [[Vorgaben für neue Timer]] — Priorität, Lebensdauer und Weckzeit
- [[EPG-Regeln]] — Titel, Untertitel und Beschreibung korrigieren

**Weiteres**

- [[Fehlerbehebung]] — Logs, Meldungen und ihre Ursachen, Hilfsprogramme

## Lizenz

GPLv2, siehe [COPYING](https://github.com/MINIXJR/vdr-epg-daemon/blob/master/COPYING).

---
[[Home]] | [[Unterschiede zum Original]] ▶

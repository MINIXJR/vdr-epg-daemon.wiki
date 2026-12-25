# Unterschiede zum Original

Diese Seite listet alles auf, was meine Forks vom Original unterscheidet. Im übrigen Wiki sind diese Punkte mit **[Fork/MINIXJR]** gekennzeichnet.

Stand: 25.12.2026, verglichen mit horchis epgd 1.4.38, epg2vdr 1.2.32 und scraper2vdr 1.1.5. Meine Forks beruhen auf denselben Versionen. Was horchi danach geändert hat, ist noch nicht enthalten.

## Neue Funktionen

| Funktion | Original | Fork |
|---|---|---|
| [[Timerkonflikte]] erkennen | zählt benötigte Transponder gegen die Zahl der Tuner | rechnet mit den Empfangsgeräten jedes VDR, auch gebündelten Tunern und IPTV |
| Timerkonflikte anzeigen | Mail und Meldung | zusätzlich im WebIf und am Fernseher |
| Timerkonflikte lösen | von Hand | Vorschlag und Verschieben auf einen anderen VDR, Warnung beim Speichern |
| [[Timer automatisch verteilen]] | der erste VDR übernimmt | epgd wählt für *Auto* einen VDR ohne Konflikt und verschiebt bei späteren Konflikten (abschaltbar) |
| Tuner für Live-TV freihalten | – | einstellbar je VDR |
| [[Gemeinsame Aufnahmeordner]] | nur für das ganze Videoverzeichnis (ja/nein) | Netzlaufwerke werden erkannt, ein Eintrag je Aufnahme |
| NAS nicht erreichbar | Aufnahmen gelten als gelöscht | Einträge bleiben eine einstellbare Zahl von Tagen |
| [[Fehlerstellen in Aufnahmen]] | – | Anzahl, Position und Einordnung im WebIf |
| Aufnahme wiederholen lassen | – | Knopf *Noch einmal aufnehmen* |
| [[EPG-Regeln]] | – | Titel, Untertitel und Beschreibung der Sendungen (extern und DVB) durch eigene Regeln korrigieren, mit Vorschau im WebIf |
| Dauer als Suchkriterium | – | Mindest- und Höchstdauer in Suche und Suchtimer, siehe [[Timer und Suchtimer]] |
| [[Vorgaben für neue Timer]] | Weckzeit fest 48 Stunden | Priorität, Lebensdauer und Weckzeit einstellbar, Weckzeit auch je Suchtimer |

## Geändertes Verhalten

**epgd und epghttpd**

- Geplante Timer von Suchtimern werden nach EPG-Änderungen erneut geprüft und entfernt, wenn die Sendung nicht mehr passt oder die Folge schon aufgenommen oder geplant ist ([[Timer und Suchtimer]]). Im Original wird das nur beim Anlegen geprüft.
- Hat ein Suchtimer keine Priorität oder Lebensdauer, gilt der Standard des aufnehmenden VDR. Im Original wird 0 gesetzt.
- Die Übersicht zeigt jede Aufnahme nur einmal statt einmal je VDR ([[Gemeinsame Aufnahmeordner]]).
- *Laufende Aufnahmen* enthält nur Timer, die wirklich aufnehmen, *Letzte Aufnahmen* nur fertige Aufnahmen.
- Neue Aufnahmen werden in Schritten von etwa einer Minute mit Serien- und Filmdaten versorgt. So blockieren viele neue Aufnahmen auf einmal die Timer-Aufträge nicht.

**epg2vdr**

- Eine Aufnahme, die durch das Beenden oder einen Absturz von VDR unterbrochen wurde, gilt als fehlgeschlagen. Ein Suchtimer kann sie dann wiederholen.
- Wird eine laufende Aufnahme abgebrochen, steht ihr Ergebnis nach ein bis zwei Minuten fest. Bisher blieb der Timer auf *läuft*, bis die nächste Aufnahme dieses VDR endete. Wer den Timer selbst ausschaltet oder löscht, bekommt den Status *gelöscht*, und ein Suchtimer nimmt keine Wiederholung auf. Sonst gilt die Aufnahme als fehlgeschlagen.
- Der letzte Timer eines VDR lässt sich löschen. Bisher konnte er sofort wieder erscheinen.
- Startet eine Aufnahme, während das Plugin die Aufnahmeliste abgleicht, geht der Start nicht mehr verloren.
- Wird ein Timer auf einen anderen VDR verschoben, bleibt sein Eintrag in der Auftragshistorie erhalten.
- Das Plugin beendet sich beim Stoppen von VDR sauber, auch wenn es gerade die Datenbank aktualisiert.

**scraper2vdr**

- Seriendaten werden auch für gemeinsame Aufnahme-Einträge geladen.

## Branches

Jedes Thema liegt in einem eigenen Branch, damit sich jeder herauspicken kann, was er braucht. Die Branches stehen am Ende der Funktionsseiten und in den READMEs. Der Branch mit allen Änderungen steht unter [[Installation]].

Für die übrigen Punkte:

| Thema | Repository | Branch |
|---|---|---|
| Aufnahmen in der Übersicht nur einmal | epgd | `pr/overview-recordings-once` |
| nur laufende bzw. fertige Aufnahmen in der Übersicht | epgd | `pr/overview-running-timers`, `pr/overview-finished-recordings` |
| Prüfung geplanter Timer, Dauer als Suchkriterium | epgd, epg2vdr | `pr/searchtimer-duration` |
| Seriendaten in Schritten | epgd | `pr/recording-rescrap` |
| verlorener Aufnahmestart | epg2vdr | `pr/lost-recording-trigger` |
| sauberes Beenden, unterbrochene Aufnahmen | epg2vdr | `pr/update-thread-stop` |
| Status abgebrochener Aufnahmen | epg2vdr | `pr/stopped-recording-state` |
| Löschen des letzten Timers | epg2vdr | `pr/delete-last-timer` |

---
◀ [[Home]] | [[Home]] | [[Installation]] ▶

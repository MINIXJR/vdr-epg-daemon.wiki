# EPG-Regeln

**[Fork/MINIXJR]**

Eigene Regeln korrigieren Titel, Untertitel und Beschreibung der Sendungen, bevor Suchtimer, Episodenerkennung und WebIf damit arbeiten. Die Regeln stehen im WebIf unter *Einstellungen → EPG-Regeln* und sind mit dem Recht zum Ändern der Konfiguration bearbeitbar.

Das ist vor allem für Suchtimer wichtig: Heißt eine Sendung einmal „Tierklinik (358)“ und bei der Wiederholung „Tierklinik“, erkennt epgd die Wiederholung nicht und nimmt sie noch einmal auf.

## Für welche Daten die Regeln gelten

| EPG | Korrektur |
|---|---|
| externe Quellen (z.B. sngtv, tvm, xmltv) | epgd, vor dem Speichern |
| EPG der Sender (DVB) | epg2vdr auf dem VDR, der das EPG in die Datenbank schreibt |

Das VDR-Plugin epgfixer kann Sendungen aus externen Quellen nicht korrigieren: epg2vdr legt sie selbst im VDR an, sie kommen bei epgfixer nie an. Läuft epgfixer für DVB weiter, dort dieselben Regeln ausschalten, sonst wird manche Korrektur doppelt ausgeführt.

Für DVB muss auf diesem VDR ein epg2vdr laufen, das die Regeln kennt. Ein älteres speichert das EPG unkorrigiert.

Schon gespeicherte Sendungen passt epgd nach jeder Änderung der Regeln an, auch die von DVB.

## Erste Regel: Nummer am Ende des Titels entfernen

1. *Einstellungen → EPG-Regeln → Neue Regel*
2. *Text ersetzen*, Feld *Titel* ankreuzen, Muster `\s*\(\d+\)$`, Ersatztext leer lassen
3. Bedingung: Feld *Untertitel*, Muster `.+`. So bleiben Spielfilme wie „Titel (2)“ unverändert, denn sie haben meist keinen Untertitel.
4. *Vorschau* ansehen, *übernehmen*, danach die Liste *speichern*

**Vorsicht:** Bei manchen Sendungen haben mehrere Folgen denselben Untertitel und unterscheiden sich nur durch die Nummer. Ohne Nummer hält der Suchtimer sie für dieselbe Folge und nimmt nur eine auf. Solche Sendungen lassen sich im Muster ausnehmen, z.B. mit `^(?!Sag die Wahrheit)(.*?)\s*\(\d+\)$` und dem Ersatztext `$1`.

Mit dem Speichern wendet epgd die Regeln auf die schon geladenen Sendungen an, neue Sendungen korrigiert er beim Laden.

## Reihenfolge

Die Regeln laufen von oben nach unten, jede arbeitet mit dem Ergebnis der vorherigen. Am Griff lassen sie sich verschieben. Mehrere markierte Regeln lassen sich zusammen einschalten, verschieben oder löschen.

## Zwei Arten von Regeln

| Art | Wirkung | Beispiel |
|---|---|---|
| Text ersetzen | ersetzt den Treffer in jedem angekreuzten Feld, ein leerer Ersatztext löscht ihn, `$1` ist die erste Klammer | `: Teil (\d+)$` → ` ($1)` |
| Benannte Gruppen übernehmen | verteilt Teile eines Feldes auf andere Felder | `^(?<title>Tatort): (?<shorttext>.*)$` |

Gruppen: `title`, `shorttext`, `description`, mit `a` davor wird angehängt, mit `p` davor vorangestellt. `genre`, `country` und `year` füllen nur leere Felder, `rating` überschreibt die Altersfreigabe.

Sind beim Ersetzen mehrere Felder angekreuzt, wird jedes für sich bearbeitet. Eine Bedingung wird nur einmal geprüft, bevor das erste Feld geändert ist. Einen Titel leert eine Regel nie.

## Rückgängig machen

epgd bewahrt den Text des Anbieters auf. Wird eine Regel gelöscht oder ausgeschaltet, stehen nach dem Speichern wieder die alten Texte da. Ausnahme: Genre, Land, Jahr und Altersfreigabe bleiben stehen, bis die Sendung vorbei ist.

## Geplante Timer

Timer bleiben bestehen, wenn eine Regel den Titel ihrer Sendung ändert. Der Eintrag in der Auftragshistorie wird angepasst, damit eine Wiederholung weiter erkannt wird. Der Aufnahmename kann sich ändern.

Suchtimer laufen erst, wenn geänderte Regeln angewendet sind. Gelingt das nicht, z.B. weil die Datenbank gerade gesperrt ist, versucht epgd es jede Minute erneut. Nach 15 Minuten laufen die Suchtimer trotzdem, damit keine Aufnahme verpasst wird. Dann kann ein doppelter Timer entstehen.

## Bereits aufgenommene Folgen

Die Auftragshistorie behält den damaligen Titel. Suchtimer vergleichen trotzdem mit beiden Fassungen, dem damaligen und dem korrigierten Titel. Eine Folge, die als „Tierklinik (358)“ aufgenommen wurde, wird also nicht noch einmal aufgenommen, wenn sie jetzt „Tierklinik“ heißt. Umgekehrt gilt das nicht: Wird eine Regel gelöscht, erkennt der Suchtimer Folgen, die mit ihr aufgenommen wurden, eventuell nicht mehr.

Gilt eine Regel nur für einen Teil der Quellen oder Kanäle, kann für eine Folge, die auf einem anderen noch mit Nummer im Titel steht, ein zweiter Timer entstehen.

## Regeln von epgfixer übernehmen

*Importieren …* liest eine `regexp.conf` als Datei oder eingefügten Text und zeigt je Zeile, ob sie verwendbar ist. Die übernommenen Regeln sind zuerst ausgeschaltet und gelten für alle Kanäle und die im Dialog gewählten Quellen. Als Name dient der Kommentar über der Regel, ohne Kommentar eine kurze Beschreibung. Steht dieselbe Ersetzung für mehrere Felder direkt untereinander, wird daraus eine Regel. Die Datei selbst ändert sich nicht.

## Branch

Die EPG-Regeln bauen auf meinen übrigen Änderungen auf und haben deshalb keinen eigenen Branch. Sie sind im Branch `MINIXJR` von epgd und epg2vdr enthalten.

Neue Tabellen `epgrules` und `timersdonerules` und neue Spalten in `events`, epgd legt sie beim Start an. Deshalb zuerst epgd installieren, dann epg2vdr.

---
◀ [[Vorgaben für neue Timer]] | [[Home]] | [[Fehlerbehebung]] ▶

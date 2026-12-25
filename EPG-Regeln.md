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

## Reguläre Ausdrücke

Die Muster sind reguläre Ausdrücke nach **PCRE2** (Perl Compatible Regular Expressions, die Syntax von Perl). Damit gehen z.B. auch `\d`, `\s`, `\b`, `.*?`, `(?!…)`, `(?<=…)` und benannte Gruppen `(?<name>…)`. epgd und epg2vdr benutzen dieselbe Prüfung und die PCRE2-Bibliothek des Systems, unter Ubuntu 24.04 ist das Version 10.42. Die vollständige Syntax steht in der [Dokumentation von PCRE2](https://www.pcre.org/current/doc/html/pcre2syntax.html).

Zum Ausprobieren auf Seiten wie [regex101](https://regex101.com) die Variante *PCRE2* wählen. Ausdrücke in Suchtimern wertet dagegen die Datenbank aus, den Platzhalter `{title}` (siehe unten) gibt es dort nicht.

- Das Muster steht ohne umschließende `/`.
- Es passt an jeder Stelle des Textes, `^` und `$` binden es an Anfang und Ende.
- *Groß-/Kleinschreibung ignorieren* und *Alle Treffer ersetzen* sind eigene Schalter im Dialog. Ohne den zweiten wird nur der erste Treffer ersetzt.
- Weitere Optionen lassen sich an den Anfang des Musters schreiben, z.B. `(?s)`, damit `.` auch Zeilenumbrüche in der Beschreibung trifft.
- Im WebIf angelegte Regeln arbeiten mit UTF-8: `.` und `\w` treffen auch einen Umlaut. Importierte Regeln behalten die Schalter aus der Datei. Fehlt dort `u`, zählt ein Umlaut als zwei Zeichen, `\w` trifft ihn nicht, und *Groß-/Kleinschreibung ignorieren* wirkt nur auf A bis Z.
- Im Ersatztext stehen `$1` oder `${name}` für eine Gruppe, `$$` für ein Dollarzeichen und `\U…\E` für Großbuchstaben.
- Ein ungültiges Muster lehnt der Dialog mit einer Fehlermeldung ab. Ist ein Muster für eine Sendung zu aufwendig, wird es dort übersprungen und eine Warnung ins Log geschrieben.

## Titel vor dem Untertitel entfernen

Manche Sender wiederholen den Titel am Anfang des Untertitels, z.B. „Der Grinch Fantasy, USA 1999“ bei der Sendung „Der Grinch“. Dafür gibt es ab epgd 1.4.38 (Build 429) und epg2vdr 1.2.32 (Build 248) den Platzhalter `{title}`. Er steht im Muster für den Titel der Sendung, so wie ihn die Regeln darüber hinterlassen haben:

| Feld der Regel | Wert |
|---|---|
| Art | *Text ersetzen* |
| Feld | *Untertitel* |
| Muster | `^{title}(?:[\s:\|\/]+\|$)` |
| Ersatztext | leer |
| *Groß-/Kleinschreibung ignorieren* | an |

Die Regel gehört weit nach oben, damit die folgenden schon den gekürzten Untertitel sehen. Sonderzeichen im Titel stören nicht. Der Platzhalter geht auch im Muster der Bedingung, nicht im Ersatztext. Ein älteres epg2vdr kennt ihn nicht, dort bewirkt die Regel nichts.

Fehlt eine Beschreibung, verschiebt der VDR einen langen Untertitel in die Beschreibung, bevor die Regeln laufen. Dann bleibt der Titel dort stehen.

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

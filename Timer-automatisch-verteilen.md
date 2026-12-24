# Timer automatisch verteilen

> **[Fork/MINIXJR] Nur in meinen Forks.** Im Original übernimmt einen Timer mit VDR *Auto* immer der VDR, der ihn zuerst abholt.

Bei mehreren VDRs kann epgd die Timer so verteilen, dass möglichst keine [[Timerkonflikte]] entstehen. Das gilt nur für Timer mit VDR **Auto**. Ein fest eingestellter VDR bleibt fest.

Die Funktion ist nach der Installation **ausgeschaltet**.

## Einschalten

1. Auf **allen** VDRs epg2vdr aus meinem Fork installieren, siehe [[Installation]]. Mit einer älteren Version können beim Verschieben Timer doppelt bleiben oder als gelöscht gelten.
2. Bei jedem VDR, der Timer bekommen soll, *Im Netz teilen* in epg2vdr einschalten.
3. *Einstellungen → System*: **Timer ohne festen VDR („Auto“) automatisch auf die VDR verteilen** anhaken.
4. Suchtimer auf VDR *Auto* stellen, wenn es egal ist, welcher VDR aufnimmt.

## Beim Anlegen

Für einen neuen Aufnahme-Timer wählt epgd einen VDR, der den Sender empfängt und zu dieser Zeit einen passenden Tuner frei hat. Das gilt für Timer von Suchtimern und für neue Timer aus dem WebIf.

Passen mehrere VDRs, entscheidet:

1. die Reihenfolge der VDRs laut Einstellung
2. laufende VDRs vor ausgeschalteten
3. der VDR mit den wenigsten Timern in dieser Zeit

Passt der Timer nirgends ohne Konflikt, wird er trotzdem angelegt und der Konflikt gemeldet. Kommt kein VDR infrage, bleibt der Timer auf *Auto*, und der erste VDR übernimmt ihn.

Ein ausgeschalteter VDR kommt nur infrage, wenn epgd ihn wecken darf und seine MAC-Adresse kennt:

- Die Weckzeit des Timers ist größer als 0, siehe [[Vorgaben für neue Timer]].
- Die MAC-Adresse trägt epg2vdr selbst in die Datenbank ein. Sie gehört zu dem Netzwerkgerät, das in epg2vdr unter *SVDRP Interface* gewählt ist.

Ob das Wecken wirklich funktioniert, prüft epgd **nicht**. Wake-on-LAN muss am VDR eingerichtet sein. Ausprobieren lässt es sich mit *Wecken* in der [[Weboberfläche]].

## Bei späteren Konflikten

Ein Konflikt kann auch später entstehen, etwa durch einen neuen Timer oder eine verschobene Sendung. epgd prüft das nach jedem Lauf der Suchtimer und etwa alle 15 Minuten. Löst das Verschieben eines Timers den Konflikt, geschieht es von selbst.

Damit dabei keine Aufnahme verloren geht, läuft es in zwei Schritten:

1. Der neue VDR bekommt eine Kopie des Timers. Der alte Timer bleibt bestehen.
2. Erst wenn der neue VDR die Kopie übernommen hat, wird der alte Timer gelöscht.

Bis der neue VDR die Kopie übernommen hat, stehen deshalb beide Timer in der Liste. Ist er ausgeschaltet, kann das dauern, bis er das nächste Mal läuft. epgd weckt ihn spätestens zur eingestellten Weckzeit vor der Aufnahme. Lehnt der neue VDR die Kopie ab oder übernimmt er sie nicht bis 15 Minuten vor Beginn, bleibt der alte Timer, wo er war.

Jede Verschiebung steht unter *Timer → Meldungen*.

### Was nicht verschoben wird

- laufende Aufnahmen
- Timer, die in weniger als 15 Minuten beginnen
- von Hand angelegte Timer und solche, die im WebIf oder im Menü von epg2vdr geändert wurden
- Timer von Suchtimern mit festem VDR

## Eingreifen

| Aktion | Folge |
|---|---|
| Timer selbst auf einen anderen VDR legen | er bleibt dort |
| Verschobenen Timer löschen | die Sendung wird nicht noch einmal verschoben, Ausnahme siehe [Grenzen](#grenzen) |
| Suchtimer von *Auto* auf einen festen VDR stellen | seine geplanten Timer ziehen dorthin um, auch wenn dadurch ein Konflikt entsteht |
| Suchtimer auf *Auto* stellen | seine geplanten Timer werden nur bei einem Konflikt verschoben |
| Verteilung ausschalten | begonnene Verschiebungen werden beendet, neue gibt es nicht |

## Einstellungen

**WebIf** (*Einstellungen → System*)

| Einstellung | Standard |
|---|---|
| Timer ohne festen VDR („Auto“) automatisch auf die VDR verteilen | aus |
| Reihenfolge der VDR beim Verteilen und Verschieben von Timern | keiner angehakt = laufende zuerst, dann nach Auslastung |

Ist auf einem VDR *Tuner für Live-TV freihalten* eingeschaltet, berücksichtigt das auch die Verteilung, siehe [[Timerkonflikte]].

## Grenzen

- Es wird je Konflikt immer nur ein einzelner Timer verschoben. Lässt sich der Konflikt so nicht lösen, bleibt er bestehen und wird gemeldet.
- Die Priorität der Timer spielt keine Rolle, und epgd sucht auch keine Wiederholung als Ersatz.
- Umschalt-Timer, wöchentliche Timer ohne Tag und am Fernseher mit *Auto* angelegte Timer werden nicht verteilt.
- Ist der alte VDR ausgeschaltet, löscht er den verschobenen Timer erst nach dem nächsten Start.
- Wer einen Timer im eigenen Timer-Menü von VDR ändert, verhindert damit das Verschieben nicht. Im WebIf und im Menü von epg2vdr geänderte Timer bleiben dagegen, wo sie sind.
- Wurde ein verschobener Timer gelöscht und besteht der Konflikt nach zwei Tagen noch, verschiebt epgd die Sendung erneut.
- Es gelten auch die Grenzen der Konfliktprüfung, siehe [[Timerkonflikte]].

## Branches

| epgd | epg2vdr |
|---|---|
| `pr/timer-distribution` | `pr/move-timer-done`, `pr/delete-last-timer` |

---
◀ [[Timerkonflikte]] | [[Home]] | [[Gemeinsame Aufnahmeordner]] ▶

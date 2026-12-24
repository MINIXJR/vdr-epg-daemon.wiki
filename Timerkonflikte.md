# Timerkonflikte

> **[Fork/MINIXJR] Nur in meinen Forks.** Das Original kennt nur eine einfachere Prüfung, die Transponder und Tuner zählt und Konflikte per Mail und Meldung anzeigt.

Ein Timerkonflikt entsteht, wenn ein VDR mehrere Timer nicht gleichzeitig aufnehmen kann, weil ihm passende Tuner fehlen. epgd erkennt solche Konflikte vorab, schlägt eine Lösung vor und verschiebt den Timer auf Wunsch auf einen anderen VDR.

## Wie gerechnet wird

Jeder VDR meldet über epg2vdr, welche Empfangsgeräte er hat und welche Sender jedes davon empfängt. Damit berücksichtigt die Prüfung auch:

- **Gebündelte Tuner:** Hängen zwei Sat-Tuner an einem Kabel, können sie nur Sender derselben Satellitenebene gleichzeitig empfangen.
- **IPTV:** Jedes IPTV-Gerät zählt als eigener Tuner.
- **Vor- und Nachlauf:** Auch wenn sich nur diese überschneiden, ist es ein Konflikt.

Gerechnet wird nur an einer Stelle, in epgd. WebIf und Fernseher zeigen daher dasselbe.

## Im WebIf

| Ort | Anzeige |
|---|---|
| Übersicht | je Konflikt eine Karte mit den beteiligten Timern und dem Vorschlag |
| Timerliste | Status *Konflikt*, auch als Filter im Spaltenkopf |
| Timerdialog | Warnung vor dem Speichern |

### Konflikt lösen

Unter den beteiligten Timern steht der **Vorschlag**: welcher Timer auf welchen VDR passt. *Verschieben* führt ihn aus. Unter **Andere Möglichkeiten** stehen die übrigen Kombinationen. Passt ein Timer auf einen VDR nicht, steht der Grund dabei:

| Grund | Bedeutung |
|---|---|
| Sender nicht empfangbar | kein Gerät dieses VDR empfängt den Sender |
| Konflikt mit … | dort gäbe es einen neuen Konflikt |
| Kein Tuner für Live-TV frei | siehe [unten](#tuner-für-live-tv-freihalten) |
| Kann nicht geweckt werden | der VDR ist aus, und Wecken ist abgeschaltet oder seine MAC-Adresse unbekannt |
| VDR meldet keine Geräte | epg2vdr auf diesem VDR ist zu alt oder lief noch nicht |
| Aufnahme läuft bereits | laufende Aufnahmen werden nicht verschoben |

*Kein einzelner Timer löst den Konflikt* bedeutet: Ein einziges Verschieben reicht nicht, es gibt deshalb keinen Vorschlag.

### Welcher Vorschlag kommt zuerst?

1. Timer aus Suchtimern ohne festen VDR vor fest zugeordneten
2. Reihenfolge der VDRs laut Einstellung
3. laufende VDRs vor ausgeschalteten
4. der VDR mit den wenigsten Timern in dieser Zeit

### Beim Speichern

Erzeugt ein Timer einen Konflikt, warnt das WebIf vor dem Speichern. Zur Wahl stehen *Auf … speichern* für jeden passenden VDR und *Trotzdem speichern*.

### Automatisch lösen

Ist die Verteilung eingeschaltet, verschiebt epgd Timer aus Suchtimern mit VDR *Auto* bei einem Konflikt von selbst, siehe [[Timer automatisch verteilen]]. Angezeigt werden dann nur die Konflikte, die übrig bleiben.

## Am Fernseher

epg2vdr prüft regelmäßig die Timer des eigenen VDR und fragt bei einem Konflikt:

> Timerkonflikt am …! Anzeigen?

*OK* öffnet die Seite **Timerkonflikte**, sie steht auch im Menü des Plugins. Dort sind die Konflikte aller VDRs aufgeführt.

| Taste | Funktion |
|---|---|
| Rot | *Verschieben* – auf den vorgeschlagenen VDR oder nach Auswahl |
| Grün | *Aus* – Timer ausschalten |
| Gelb | *Löschen* |
| Blau | *Wiederholung* – andere Ausstrahlungen suchen |

Dieselbe Frage erscheint sofort, wenn ein im OSD gespeicherter Timer einen Konflikt hat. Solange der Konflikt besteht, wiederholt sich die Meldung bei jeder Prüfung.

Voraussetzung: epghttpd läuft, und *Im Netz teilen* ist in epg2vdr eingeschaltet. Adresse und Zugang holt sich das Plugin aus der Datenbank, einzustellen ist dafür nichts.

## Tuner für Live-TV freihalten

Mit dieser Einstellung gilt es auch als Konflikt, wenn kein Tuner mehr zum Fernsehen frei bleibt. Die freien Tuner müssen zusammen alle Sender abdecken, die der VDR empfängt. Bei gebündelten Tunern bleiben dafür alle Tuner des Kabels frei. Gibt es nur ein IPTV-Gerät, meldet schon eine einzelne IPTV-Aufnahme einen Konflikt.

Die Einstellung gilt je VDR und immer, nicht nur zu bestimmten Zeiten. Sie reserviert nichts in VDR selbst, sie wirkt nur auf Prüfung und Vorschläge.

## Einstellungen

**epg2vdr** (OSD, je VDR)

| Einstellung | `setup.conf` | Standard |
|---|---|---|
| Tuner für Live-TV freihalten | `epg2vdr.KeepLiveTuner` | nein |
| Timerkonflikte prüfen alle (min) | `epg2vdr.ConflictCheckInterval` | 30, 0 = aus |
| Timerkonflikte nicht während der Wiedergabe melden | `epg2vdr.ConflictNotWhileReplaying` | nein |

Beginnt der Konflikt in weniger als zwei Stunden, erscheint die Meldung auch während der Wiedergabe.

**WebIf** (*Einstellungen → System*)

| Einstellung | Standard |
|---|---|
| Reihenfolge der VDR beim Verteilen und Verschieben von Timern | keiner angehakt = laufende zuerst, dann nach Auslastung |

Zusätzlich schickt epgd Mails und Meldungen zu Konflikten. Die Mailadresse steht unter *Einstellungen → Profil*.

## Grenzen

- Geprüft habe ich die Erkennung nur mit DVB-S/S2 (auch zwei Tuner an einem Kabel) und dem Plugin IPTV. Andere Empfangsarten wie DVB-C und DVB-T und andere Empfangs-Plugins wie SAT>IP sind nicht getestet.
- Timer mit VDR *Auto* zählen erst mit, wenn ein VDR sie übernommen hat.
- Vor- und Nachlauf kennt erst der VDR. Noch nicht übernommene Timer rechnet epgd ohne.
- Bei wiederholenden Timern zählt nur der nächste Termin.
- Verschlüsselung (CAM) wird nicht berücksichtigt.
- VDR verlegt laufende Aufnahmen nicht auf ein anderes Kabel. Bei zwei Kabeln kann deshalb ein Konflikt übersehen werden.

## Branches

| epgd | epg2vdr |
|---|---|
| `pr/vdr-tables`, `pr/timer-conflict-check`, `pr/webif-timer-conflicts` | `pr/tuner-capabilities` |
| `pr/timer-move-proposals` | `pr/keep-live-tuner` |
| `pr/timer-conflict-osd` | `pr/timer-conflict-osd`, `pr/move-timer-done` |

---
◀ [[scraper2vdr]] | [[Home]] | [[Timer automatisch verteilen]] ▶

# Fehlerstellen in Aufnahmen

> **[Fork/MINIXJR] Nur in meinen Forks.** Im Original werden Fehlerstellen weder ausgewertet noch angezeigt.

Bei gestörtem Empfang merkt sich VDR, an welchen Stellen einer Aufnahme etwas fehlt oder beschädigt ist. epg2vdr wertet das aus, und das WebIf zeigt, wie viele Stellen es sind, wo sie liegen und ob sie die Sendung selbst betreffen.

Voraussetzung ist VDR ab 2.7.2. In Aufnahmen älterer Versionen sind die Stellen nicht vermerkt.

## Warum nicht einfach der Fehlerzähler von VDR?

VDR zählt einzelne Fehler. Die Zahl sagt wenig darüber, wie sehr eine Aufnahme leidet: Eine einzige Störung kann Tausende Fehler ergeben, und oft liegt sie im Vorlauf. epg2vdr fasst deshalb Fehler, die höchstens 10 Sekunden auseinanderliegen, zu einer **Stelle** zusammen und ordnet jede ein.

## Einordnung

| Anzeige | Bedeutung |
|---|---|
| in der Sendung | die Sendung ist betroffen |
| in der Werbung | zwischen den Schnittmarken |
| außerhalb der Sendung | im Vor- oder Nachlauf |
| unsicher | lässt sich nicht sicher zuordnen |

Als Grundlage dient die erste vorhandene Quelle:

1. **Schnittmarken**, z. B. von markad
2. **VPS-Zeiten**, die markad erkannt hat
3. **EPG-Zeiten**

Die EPG-Zeiten sind nur geplant. Stellen nahe am geplanten Beginn oder Ende gelten dann als *unsicher*. Bei geschnittenen Aufnahmen zählt jede Stelle als *in der Sendung*.

## Anzeige im WebIf

- **Aufnahmen und Übersicht:** ein Warnzeichen mit der Zahl der Stellen *in der Sendung*. Ohne solche Stellen erscheint nichts.
- **Detailansicht:** die Stellen mit Position, Einordnung und verwendeter Quelle. *Vorhanden, Stellen unbekannt* bedeutet: VDR hat Fehler gezählt, ihre Positionen aber nicht vermerkt.

## Noch einmal aufnehmen

Der Knopf *Noch einmal aufnehmen* in der Detailansicht markiert die Aufnahme in der Auftragshistorie als fehlgeschlagen. Passende Suchtimer nehmen dann die nächste Wiederholung auf, sofern kein anderer Eintrag der Historie sie sperrt. Die vorhandene Aufnahme bleibt erhalten.

Der Knopf erscheint nur, wenn die Aufnahme in der Auftragshistorie als erfolgreich steht und der Benutzer Timer bearbeiten darf. Automatisch wird wegen Fehlerstellen nichts wiederholt.

## Einstellungen

WebIf, *Einstellungen → System*:

| Einstellung | Standard |
|---|---|
| Fehlerstellen gelten so nah am Beginn oder Ende der Sendung als unsicher (Minuten) | 5 |
| Schnittmarken für die Fehlerstellen stündlich prüfen bei Aufnahmen der letzten (Tage, 0 = nie) | 14 |

Schnittmarken entstehen oft erst nach der Aufnahme, deshalb wird regelmäßig nachgesehen. Ältere Aufnahmen prüft der VDR nur nach seinem Start und wenn sich seine Aufnahmeliste ändert. So laufen die Platten eines NAS nicht jede Stunde an.

## Branches

| epgd | epg2vdr |
|---|---|
| `pr/recording-errors` | `pr/recording-errors` |

---
◀ [[Gemeinsame Aufnahmeordner]] | [[Home]] | [[Vorgaben für neue Timer]] ▶

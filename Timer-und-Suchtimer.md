# Timer und Suchtimer

## Wie ein Timer entsteht

1. Im WebIf, am Fernseher oder durch einen Suchtimer entsteht ein **Auftrag** in der Datenbank.
2. epg2vdr auf dem gewählten VDR übernimmt ihn und legt den Timer in VDR an. Zeiten, Vor- und Nachlauf kommen vom VDR.
3. Die Daten des Timers fließen in die Liste zurück.

Ist der VDR aus, bleibt der Auftrag liegen, bis er wieder läuft. epgd kann ihn dafür wecken, siehe [unten](#wecken).

Als VDR ist auch **Auto** möglich. Den Timer übernimmt dann der VDR, der ihn zuerst abholt. **[Fork/MINIXJR]** Auf Wunsch wählt epgd stattdessen einen VDR ohne Konflikt, siehe [[Timer automatisch verteilen]].

## Die Reiter der Seite Timer

| Reiter | Inhalt |
|---|---|
| Timer | geplante und laufende Timer |
| Suchtimer | Suchtimer und gespeicherte Suchen |
| kürzliche Aufträge | kürzlich ausgeführte, gelöschte und fehlgeschlagene Timer |
| Auftragshistorie | alles, was je geplant oder aufgenommen wurde |
| asynchrone Aufträge | Aufträge, die ein VDR noch nicht abgeholt hat |
| Meldungen | Meldungen von epgd zu Timern |

Timer mit einem Konflikt haben den Status *Konflikt* und lassen sich danach filtern. **[Fork/MINIXJR]** Siehe [[Timerkonflikte]].

## Suche

Der Suchbegriff wird in Titel, Kurztext und Beschreibung gesucht, je nach Auswahl.

| Suchmodus | Bedeutung |
|---|---|
| exakte Übereinstimmung | das Feld entspricht genau dem Begriff |
| enthalten in | der Begriff kommt vor |
| Muster | `%` steht für beliebig viele Zeichen, `_` für genau eines |
| regulärer Ausdruck | z. B. `^Tatort` |
| PCRE Ausdruck | regulärer Ausdruck, bei MariaDB Perl-kompatibel |

Weitere Kriterien:

- **Staffel, Folge, Jahr** nehmen eine Zahl oder einen Bereich: `5`, `2-` (ab 2), `-2012` (bis 2012), `5-10`
- Kategorie, Genre und Tipps
- Kanäle, auch als Ausschluss oder Nummernbereich
- Sendungsbeginn und Wochentage

*Ignoriere fehlende EPG Info* lässt Sendungen auch dann zu, wenn eine Angabe wie Staffel oder Jahr fehlt.

Eine Suche lässt sich speichern, in die Schnellwahl aufnehmen oder in einen Suchtimer umwandeln.

## Suchtimer

Ein Suchtimer legt für seine Treffer automatisch Timer an. Es gibt ihn für Aufnahmen und zum Umschalten. Zusätzlich zu den Suchkriterien:

| Einstellung | Bedeutung |
|---|---|
| Wiederholungen vermeiden | Treffer mit gleichem Titel und/oder Kurztext wie eine geplante oder aufgenommene Sendung werden verworfen |
| bevorzugtes Sendeformat | z. B. `HD,SD`: läuft die Sendung in beiden Formaten, wird HD aufgenommen |
| VDR | fester VDR oder Auto |
| Priorität, Lebensdauer | wie bei VDR. Leer = Standard des aufnehmenden VDR **[Fork/MINIXJR]** |
| Wecken **[Fork/MINIXJR]** | eigene Weckzeit für die Timer dieses Suchtimers |

Die Treffer lassen sich vorab ansehen, auf Wunsch nur die, für die wirklich ein Timer entstünde.

## Auftragshistorie

Mit der Historie erkennt ein Suchtimer Wiederholungen. Der Status entscheidet, ob eine Sendung noch einmal aufgenommen wird:

| Status | sperrt Wiederholungen |
|---|:---:|
| Timer in Vorbereitung | ja |
| Timer bereits erstellt | ja |
| Aufnahme fertig | ja |
| Timer gelöscht | ja |
| Aufnahme fehlgeschlagen | nein |
| Timer konnte nicht erstellt werden | nein |
| Timer abgelehnt | nein |

Soll eine Sendung wieder aufgenommen werden, den Eintrag in der Historie löschen. Umgekehrt trägt *Als bereits aufgezeichnet markieren* in der Detailansicht eine Sendung ein, die nicht mehr aufgenommen werden soll.

Ob eine Aufnahme als fertig oder fehlgeschlagen gilt, steht unter [[Aufnahmen]].

## Dateiname der Aufnahme

| Modus | Ergebnis |
|---|---|
| VDR | VDR vergibt den Namen |
| Auto | wählt selbst zwischen Constable, Serie und Kategorisiert |
| Constable | Titel, Staffel, Teil und Folge aus den Episodenlisten |
| Serie | Titel und Untertitel |
| Kategorisiert | Kategorie und Titel |
| Usermode | eigene Logik |
| Template | frei aus Platzhaltern wie `%title%` und `%season%` |

Außer bei *VDR* ermittelt das Python-Skript `/etc/epgd/recording.py` den Namen. Dort lässt er sich anpassen, *Usermode* ist für eigene Regeln vorgesehen. Ein angegebenes **Verzeichnis** wird vorangestellt.

## Wecken

Hat ein ausgeschalteter VDR einen Timer noch nicht übernommen, weckt ihn epgd per Wake-on-LAN. *Wecken (Std. vorher)* im Timerdialog bestimmt, wie lange vor Beginn. Voraussetzung ist ein fester VDR. Zur Aufnahme selbst muss sich der VDR selbst wecken.

Leer bedeutet 48 Stunden, 0 schaltet das Wecken ab. Der Standard ist einstellbar **[Fork/MINIXJR]**, siehe [[Vorgaben für neue Timer]].

---
◀ [[Weboberfläche]] | [[Home]] | [[Aufnahmen]] ▶

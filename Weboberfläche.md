# Weboberfläche

Erreichbar unter `http://<epgd-Rechner>:9999`, am PC, Tablet und Handy. Die eingebaute Hilfe erklärt jede Seite im Detail, die **?**-Knöpfe öffnen den passenden Abschnitt.

Oben rechts wird der **VDR** gewählt, auf dem umgeschaltet und abgespielt wird.

## Seiten

| Seite | Inhalt |
|---|---|
| Übersicht | laufende Aufnahmen, nächste Timer, letzte Aufnahmen, Hinweise, VDRs, Speicherplatz |
| Programm | was jetzt, danach oder zu einer gewählten Zeit läuft |
| Magazin | Raster mit einer Spalte je Sender |
| Zeitleiste | Zeitstrahl mit einer Zeile je Sender |
| Timer | siehe [[Timer und Suchtimer]] |
| Aufnahmen | siehe [[Aufnahmen]] |
| Suche | siehe [[Timer und Suchtimer]] |
| Einstellungen | siehe [[Einstellungen im WebIf]] |

In der Übersicht erscheinen außerdem:

- **Timerkonflikte** mit Lösungsvorschlag **[Fork/MINIXJR]**, siehe [[Timerkonflikte]]
- die Zahl der Fehlerstellen an den letzten Aufnahmen **[Fork/MINIXJR]**, siehe [[Fehlerstellen in Aufnahmen]]

## Detailansicht einer Sendung

| Knopf | Funktion |
|---|---|
| Aufnehmen | öffnet den Timerdialog, rot bei vorhandenem Timer |
| Umschalten | schaltet den VDR um, bei künftigen Sendungen entsteht ein Umschalt-Timer |
| Live | spielt den Sender im Browser, siehe [[Streaming im Browser]] |
| Wiederholungen | sucht weitere Ausstrahlungen mit genau diesem Titel |
| « / » | vorherige und nächste Sendung des Senders |

Bei Serien gibt es zusätzlich den Reiter **Episoden**. Er zeigt die Staffeln und Folgen der Serie, wie sie auf eplists.de eingetragen sind. Von dort kommen auch die Staffel- und Folgennummern. Die Knöpfe darüber öffnen die Seite von eplists.de zum Bearbeiten.

## Schnellwahl und Kanalgruppen

Die **Schnellwahl** besteht aus eigenen Knöpfen für Uhrzeiten oder gespeicherte Suchen, z. B. `Primetime=20:15` oder `Tipps=@Tipps`. Sie wird im Profil festgelegt. Über **Kanalgruppe** lässt sich die Anzeige auf eine Gruppe aus der Kanalliste beschränken.

## Tastatur

Die Tasten gelten nicht, solange der Cursor in einem Eingabefeld steht oder ein Dialog offen ist. Sie nutzen nur Standardfunktionen aktueller Browser, eine Besonderheit gibt es am Mac: *Pos1* und *Ende* sind dort *Fn + ←* und *Fn + →*, und *Strg + Pfeiltasten* ist meist vom System belegt.

**Programm**

| Taste | Funktion |
|---|---|
| Pfeiltasten | von Karte zu Karte |
| Pos1 / Ende | erste / letzte Karte |
| Enter | Detailansicht |
| Strg + Pfeiltasten | Seite scrollen |

**Zeitleiste**

| Taste | Funktion |
|---|---|
| ← / → | vorherige / nächste Sendung |
| ↑ / ↓ | Sender darüber / darunter |
| Bild ↑ / Bild ↓ | eine Bildschirmseite Sender |
| Pos1 | laufende Sendung |
| Enter | Infofeld oder Detailansicht |
| Esc | Infofeld schließen |

## Benutzer und Rechte

Ohne Login ist die Weboberfläche für jeden im Netz bedienbar. So wird sie abgesichert:

1. *Einstellungen → Benutzer*: Benutzer anlegen, aktivieren und Rechte vergeben. Mindestens einer braucht *Konfiguration ändern* und *Benutzer konfigurieren*.
2. *Einstellungen → System*: *Login erforderlich* einschalten. Das geht erst, wenn es einen aktiven Benutzer gibt.

| Recht | erlaubt |
|---|---|
| Konfiguration lesen / ändern | Einstellungen |
| Benutzer konfigurieren | Benutzer und Rechte |
| Timer lesen / bearbeiten | Timer |
| Suchtimer lesen / bearbeiten | Suchtimer |
| Aufnahmen lesen / editieren | Aufnahmen, auch Streaming im Browser |

Mit Login hat jeder Benutzer eigene Profileinstellungen. Für HTTPS siehe `HttpTls` in der [[epgd-Konfiguration]].

## VDRs wecken und starten

Übersicht und *Einstellungen → VDRs* zeigen den Zustand jedes VDR:

- **Wecken** startet einen ausgeschalteten Rechner per Wake-on-LAN. Dafür muss seine MAC-Adresse bekannt sein.
- **VDR starten** erscheint, wenn der Rechner läuft, VDR aber nicht, und unter *System* ein Startskript eingetragen ist. Mitgeliefert wird `epgd-startvdr`. Es startet VDR per SSH als root, dafür braucht der Benutzer von epghttpd einen Schlüssel auf dem VDR.
- **Fernbedienung** braucht das Plugin osd2web ab 0.3.7. Das Original von horchi passt, einen eigenen Fork gibt es dafür nicht. Ich nutze osd2web selbst nicht. Die Verbindung läuft über epghttpd, deshalb blockiert der Browser sie auch mit HTTPS nicht.

---
◀ [[Senderzuordnung und EPG-Merge]] | [[Home]] | [[Timer und Suchtimer]] ▶

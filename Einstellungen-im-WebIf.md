# Einstellungen im WebIf

| Reiter | Inhalt |
|---|---|
| Profil | persönliche Einstellungen, mit Login je Benutzer |
| Kanäle | Sichtbarkeit, Reihenfolge und EPG-Quellen, siehe [[Zentrale Kanalliste]] und [[Senderzuordnung und EPG-Merge]] |
| Benutzer | siehe [[Weboberfläche]] |
| System | Einstellungen von epgd und epghttpd für alle |
| VDRs | alle VDRs mit Zustand und Übernahme der Kanalliste |

## Profil

| Einstellung | Bedeutung |
|---|---|
| Startseite, Seite hinter dem Logo | was beim Öffnen und beim Klick auf das Logo erscheint |
| Standard-VDR | VDR, der oben rechts vorausgewählt ist |
| Schnellwahl | ein Eintrag je Zeile: `Primetime=20:15`, `Jetzt=@Now`, `Danach=@Next`, `Tipps=@Suchname`. Mit `!` vor der Zeit ohne Linie im Raster |
| Max. Einträge | so viele Einträge werden höchstens auf einmal geladen, Standard 100 |
| Constabel-Login | persönlicher Login-Link von eplists.de |
| Dateinamen von Timern und Suchtimern | Vorgabe für den Modus, siehe [[Timer und Suchtimer]] |
| bevorzugtes Sendeformat | Vorgabe für neue Suchtimer |
| VDR | Vorgabe für neue Timer |
| Priorität, Lebenszeit **[Fork/MINIXJR]** | Vorgaben für neue Timer, siehe [[Vorgaben für neue Timer]] |
| eMail und Meldungsarten | wohin und wozu epgd Mails schickt |
| Suchoptionen standardmäßig anzeigen | erweiterte Suche aufgeklappt |
| Sortierung der Unterordner | Vorgabe für die Seite Aufnahmen |
| EPG Menü startet mit Schedule | Programm-Menü am Fernseher beginnt mit dem aktuellen Sender |
| Info bei Timer-Übernahme | kurze Meldung am Fernseher, wenn ein Auftrag ausgeführt wurde |

## System

**Timer und Aufnahmen**

| Einstellung | Standard |
|---|---|
| Login erforderlich | aus |
| Manuelle Timer in die Auftragshistorie übernehmen | an |
| Fehlgeschlagene Timeraufträge aufbewahren (Tage) | 10 |
| VDR zur Übernahme von Timern wecken (Std. vorher, 0 = aus) **[Fork/MINIXJR]** | 48 |
| Timer ohne festen VDR („Auto“) automatisch auf die VDR verteilen **[Fork/MINIXJR]** | aus, siehe [[Timer automatisch verteilen]] |
| Reihenfolge der VDR beim Verteilen und Verschieben von Timern **[Fork/MINIXJR]** | keiner angehakt |
| Meldungen aufbewahren (Tage, 0 = unbegrenzt) | 30 |
| Aufnahme gilt als vollständig ab (%) | 98 |
| Aufnahme mit VPS gilt als vollständig ab (%) | 90 |
| Länge auch bei verspätet gestarteten manuellen Timern ab Timerbeginn prüfen | an |
| Fehlerstellen gelten so nah am Beginn oder Ende der Sendung als unsicher (Minuten) **[Fork/MINIXJR]** | 5 |
| Schnittmarken für die Fehlerstellen stündlich prüfen bei Aufnahmen der letzten (Tage, 0 = nie) **[Fork/MINIXJR]** | 14 |

**Kanallogos**

Ohne eigenes Verzeichnis liegen die Logos im Ordner `channellogos` der Weboberfläche. Der Dateiname ist der Kanalname.

| Einstellung | Standard |
|---|---|
| Verzeichnis der Kanallogos | leer = `channellogos` der Weboberfläche |
| Dateiendung der Kanallogos | png |
| Kanallogos über die Kanal-ID statt den Namen suchen | aus |
| Dateinamen der Kanallogos in Großbuchstaben | aus |
| Kanalname neben dem Logo anzeigen | an |

Unter *Kanäle* zeigt ein Klick auf ein Logo, nach welcher Datei gesucht wird.

**Verzeichnisse, Skripte, Streaming, Log**

| Einstellung | Standard |
|---|---|
| Cache-Verzeichnis des epgd | leer = `CachePath` der `epgd.conf` |
| Verzeichnis für Browser-Streams | leer = `/var/tmp/epghttpd-hls` |
| Skript für den Mailversand | `epgd-sendmail` |
| Skript zum Starten eines VDR bei laufendem Host | leer = aus |
| Live-TV und Browser-Streams | siehe [[Streaming im Browser]] |
| Log-Ausgaben | Error, Warning |

`epgd-sendmail` braucht den Befehl `mail` aus dem Paket `mailutils`. Im Profil verschickt *Test* eine Testmail.

---
◀ [[Zentrale Kanalliste]] | [[Home]] | [[epg2vdr]] ▶

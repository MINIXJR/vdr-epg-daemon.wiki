# Fehlerbehebung

## Logs

```bash
journalctl -u epgd -u epghttpd
journalctl -u vdr | grep epg2vdr
```

## VDR bekommt nach einem Update weder EPG noch Timer

Wahrscheinlich passt die DB-API von epg2vdr nicht zur Datenbank. epg2vdr auf die passende Version bringen, siehe [[Installation]].

## Zugriff auf die Datenbank verweigert (Access denied)

Einträge mit leerem Benutzernamen in der Benutzertabelle haben für `localhost` Vorrang vor `'epg2vdr'@'%'`. Den Benutzer deshalb auch für `localhost` anlegen, wie in der [[Ersteinrichtung]] beschrieben.

## „Index column size too large“ beim ersten Start

Der Zeichensatz des Servers passt nicht. In der MariaDB-Konfiguration `character-set-server = latin1` setzen und andere Vorgaben zur Sortierung entfernen. UTF-8 wird nur auf Seite der Programme verwendet.

## Aufnahmen auf dem NAS tauchen auf und verschwinden wieder

Die VDRs verwenden unterschiedliche Optionen oder Zeichensätze, siehe [[Aufnahmen]].

## Es kommen keine Mails

*Test* im Profil verschickt eine Testmail. `epgd-sendmail` braucht den Befehl `mail` aus dem Paket `mailutils` und einen funktionierenden Mailversand auf dem epgd-Rechner.

## „Timerkonflikte brauchen eine neuere Version von epghttpd“ **[Fork/MINIXJR]**

epghttpd hat seine Adresse noch nicht in die Datenbank geschrieben. Entweder ist es zu alt, oder es lief nach dem Update noch nicht. epgd und epghttpd aktualisieren und starten.

## „epghttpd nicht erreichbar“ **[Fork/MINIXJR]**

- Läuft epghttpd?
- Ist das WebIf von diesem VDR aus erreichbar (Firewall, Adresse)?

Nach drei erfolglosen Prüfungen in Folge erscheint die Meldung einmal am Fernseher, danach erst wieder nach einer erfolgreichen Prüfung. Mails und Meldungen im WebIf kommen von epgd und sind davon nicht betroffen.

## „VDR meldet keine Geräte“ **[Fork/MINIXJR]**

epg2vdr auf diesem VDR ist zu alt oder lief seit dem Update noch nicht. Bis dahin ist er kein Ziel zum Verschieben.

## Aufnahmen vom NAS erscheinen trotz „automatisch“ mehrfach **[Fork/MINIXJR]**

- Stehen **alle** VDRs auf *automatisch*?
- Sprechen alle das NAS mit demselben Namen an?
- Heißt der Ordner im Videoverzeichnis überall gleich?

Bei gleichem Ordnernamen, aber verschiedenem Ort steht im Log des VDR eine Zeile mit `not used as common folder` und beiden Orten.

## Eine Einstellung in der setup.conf ist wieder weg

VDR lief beim Bearbeiten und hat die Datei beim Beenden überschrieben. VDR stoppen, ändern, starten.

## Hilfsprogramme

Sie werden mit epgd installiert und lesen direkt aus der Datenbank. Datenbank, Benutzer und Passwort kommen aus den Umgebungsvariablen `EPGDB`, `EPGDB_USER` und `MYSQL_PWD`. Ohne diese gilt die Voreinstellung `epg2vdr`, `epg2vdr` und `epg`.

| Programm | Zweck |
|---|---|
| `epgd-showtimer [<Status>]` | Timer auflisten |
| `epgd-showtimerat "<Zeit>" <VDR>` | Timer eines VDR zu einem Zeitpunkt |
| `epgd-showdones` | Auftragshistorie auflisten |
| `epgd-showmerge [<Kanal-ID>] [<bis>]` | Stand des EPG-Merge |
| `epgd-ls-channelids <channels.conf>` | Kanal-IDs für die `channelmap.conf` |
| `epgd-dropall` | Tabellen löschen, um neu zu beginnen |

---
◀ [[Vorgaben für neue Timer]] | [[Home]]

# Ersteinrichtung

Von der leeren Datenbank bis zum ersten EPG auf dem VDR. Voraussetzung: epgd und epghttpd sind auf einem Rechner installiert, epg2vdr auf jedem VDR (siehe [[Installation]]).

## 1. Datenbank anlegen

epgd braucht MariaDB. Mit vielen Sendern und Bildern sollten 3 GB oder mehr frei sein.

```sql
CREATE DATABASE epg2vdr charset utf8;
CREATE USER 'epg2vdr'@'%' IDENTIFIED BY 'epg';
CREATE USER 'epg2vdr'@'localhost' IDENTIFIED BY 'epg';
GRANT ALL PRIVILEGES ON epg2vdr.* TO 'epg2vdr'@'%';
GRANT ALL PRIVILEGES ON epg2vdr.* TO 'epg2vdr'@'localhost';
FLUSH PRIVILEGES;
```

`epg` ist nur das voreingestellte Passwort, besser ein eigenes wählen. Es wird danach in der `epgd.conf` und in den Einstellungen von epg2vdr und scraper2vdr eingetragen. Die Hilfsprogramme mit `epgd-show…` brauchen es außerdem in der Umgebungsvariable `MYSQL_PWD`, siehe [[Fehlerbehebung]].

In der MariaDB-Konfiguration (meist unter `/etc/mysql/`):

- **`bind-address`** auf die Adresse setzen, unter der die VDRs den Server erreichen, oder auskommentieren. Mit `127.0.0.1` kommt nur der eigene Rechner an die Datenbank.
- **Binäres Logging** (`log_bin`) ausschalten. Wer es braucht, setzt stattdessen `log-bin-trust-function-creators`.

### Funktion epglv

epgd vergleicht Titel mit einer eigenen Datenbankfunktion (`epglv`). Die Bibliothek kommt mit der Installation, die Funktion muss einmal angemeldet werden:

```bash
sudo epgd-import-epglv
```

Das Skript meldet sich als `root` an der Datenbank an. Vor einem Austausch der Bibliothek die Funktion erst löschen, siehe [epglv/README](https://github.com/MINIXJR/vdr-epg-daemon/blob/MINIXJR/epglv/README).

## 2. epgd einrichten

In `/etc/epgd`:

1. **`epgd.conf`** — Zugang zur Datenbank eintragen (`DbHost`, `DbUser`, `DbPass`), siehe [[epgd-Konfiguration]].
2. **`channelmap.conf`** — festlegen, welcher Sender sein EPG woher bekommt, siehe [[Senderzuordnung und EPG-Merge]]. Die eigenen Sender listet `epgd-ls-channelids <channels.conf>` auf.

Externes EPG liefern Plugins von epgd, je Anbieter eines. Die meisten gibt es als eigene Pakete.

> **Hinweis:** Das mitgelieferte Plugin `epgdata` liefert keine Daten mehr, der Dienst epgdata.com wurde eingestellt. Es dient nur noch als Beispiel für eigene Plugins.

Ohne externen Anbieter lässt sich auch nur das EPG aus dem DVB-Stream verwenden.

## 3. epgd und epghttpd starten

```bash
sudo systemctl enable --now epgd
sudo systemctl enable --now epghttpd
```

Beim ersten Start legt epgd alle Tabellen an. Deshalb immer epgd zuerst starten. Den Fortschritt zeigt:

```bash
journalctl -fu epgd
```

## 4. epg2vdr einrichten

Auf jedem VDR im OSD unter *Einstellungen → Plugins → epg2vdr*:

- **MySQL:** Host, Port, Datenbankname, Benutzer und Passwort
- **DVB/EPG in Datenbank eintragen:** Genau **ein** VDR überträgt das DVB-EPG in die Datenbank. Am sichersten steht dieser auf *ja* und alle anderen auf *nein*, siehe [[epg2vdr]].

Andere Plugins oder Patches, die das EPG verändern (z. B. noepg, epgtableid0), nicht zusammen mit epg2vdr laden.

## 5. Weboberfläche öffnen

`http://<epgd-Rechner>:9999`

Nach der Installation ist **keine Anmeldung nötig**: Jeder im Netz kann Timer ändern und Aufnahmen löschen. Zum Absichern unter *Einstellungen → Benutzer* einen Benutzer anlegen und dann unter *System* den Login einschalten. Einzelheiten unter [[Weboberfläche]].

## 6. Prüfen

- *Übersicht* zeigt epgd und alle VDRs als verbunden.
- *Programm* zeigt Sendungen.
- Am VDR ist EPG vorhanden. Mit *Neu laden* im Menü von epg2vdr wird es komplett neu geholt.

Fehlt etwas, hilft die [[Fehlerbehebung]].

---
◀ [[Installation]] | [[Home]] | [[epgd-Konfiguration]] ▶

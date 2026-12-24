# Installation

Diese Seite beschreibt die Installation meiner Forks. Bei einer Neuinstallation geht es danach mit der [[Ersteinrichtung]] weiter.

## Welcher Branch?

Der Branch **`MINIXJR`** enthält in allen drei Repositories meinen letzten Stand mit allen Änderungen. Die drei passen zusammen, so installiere ich sie auch selbst. `master` enthält meine Änderungen nicht.

Wer nur ein einzelnes Thema übernehmen möchte, findet die Branches am Ende jeder Funktionsseite. Manche bauen aufeinander auf, das steht in den Tabellen der READMEs.

```bash
git clone -b MINIXJR https://github.com/MINIXJR/vdr-epg-daemon.git
git clone -b MINIXJR https://github.com/MINIXJR/vdr-plugin-epg2vdr.git
git clone -b MINIXJR https://github.com/MINIXJR/scraper2vdr.git
```

## Bauen

Die nötigen Pakete stehen im [README von epgd](https://github.com/MINIXJR/vdr-epg-daemon/blob/MINIXJR/README.md#requirements) und im [README von epg2vdr](https://github.com/MINIXJR/vdr-plugin-epg2vdr/blob/MINIXJR/README).

epgd und epghttpd: zuerst in `Make.config` die Pfade und das Init-System anpassen, dann

```bash
make && make plugins
sudo make install && sudo make install-plugins
```

Bei einer Neuinstallation den Inhalt von `configs/` und die Dateien aus `PLUGINS/*/configs` nach `/etc/epgd` übernehmen.

Die Plugins epg2vdr und scraper2vdr werden wie andere VDR-Plugins mit `make` und `make install` gebaut.

`build-package.sh` in den Repositories baut Debian-Pakete, ist aber auf meinen Rechner zugeschnitten (feste Pfade).

## Reihenfolge

1. **Datenbank sichern.**
2. **epgd** installieren und starten. Es legt neue Tabellen und Spalten selbst an, dafür muss auch die neue `epg.dat` im Konfigurationsverzeichnis liegen. Bei großen Tabellen kann das dauern.
3. **epghttpd** starten.
4. **epg2vdr** auf allen VDRs installieren und VDR neu starten.
5. **scraper2vdr**, falls vorhanden.

Das Plugin legt keine Tabellen an. Wird epg2vdr zuerst aktualisiert, fehlen ihm Tabellen oder Spalten.

## Versionen müssen zusammenpassen

Die Datenbank hat eine eigene Versionsnummer (DB-API). Ein epg2vdr mit anderer DB-API lehnt die Datenbank ab: Der VDR bekommt dann weder EPG noch Timer aus der Datenbank, bis er aktualisiert ist. Bei einem Wechsel der DB-API deshalb alle VDRs direkt nacheinander aktualisieren.

| epgd | epg2vdr | DB-API |
|---|---|---|
| ab 1.4.33 | ab 1.2.29 | 9 |

Eine Datenbank von epgd vor 1.3.1 muss zuerst einmal mit epgd 1.4.32 gestartet werden.

## Einstellungen von epg2vdr

Am einfachsten im OSD: *Einstellungen → Plugins → epg2vdr*.

Wer stattdessen die `setup.conf` bearbeitet, muss VDR vorher stoppen. VDR schreibt die Datei beim Beenden neu und überschreibt sonst die Änderung.

---
◀ [[Unterschiede zum Original]] | [[Home]] | [[Ersteinrichtung]] ▶

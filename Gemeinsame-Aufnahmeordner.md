# Gemeinsame Aufnahmeordner

> **[Fork/MINIXJR] Nur in meinen Forks.** Das Original kennt für *Zentrale Aufnahmeablage (NAS)* nur *ja* und *nein*.

Greifen mehrere VDRs auf dasselbe NAS zu, trägt sonst jeder VDR alle Aufnahmen darauf einzeln in die Datenbank ein. Bei drei VDRs steht dann jede Aufnahme dreimal in der Liste. Mit der Einstellung *automatisch* erkennt epg2vdr Netzlaufwerke und führt jede Aufnahme dort nur einmal.

Abspielen, Umbenennen und Löschen im WebIf geht dann über jeden VDR, der Zugriff auf den Ordner hat. Aufnahmen auf der eigenen Platte bleiben beim jeweiligen VDR.

## Einschalten

*Zentrale Aufnahmeablage (NAS)* im OSD unter *Einstellungen → Plugins → epg2vdr*, bei allen VDRs:

| Wert | `epg2vdr.UseCommonRecFolder` | Bedeutung |
|---|---|---|
| nein | 0 | alle Aufnahmen gehören nur diesem VDR |
| ja (Standard) | 1 | das ganze Videoverzeichnis wird mit den anderen VDRs geteilt |
| automatisch (Netzlaufwerke) **[Fork/MINIXJR]** | 2 | nur Netzlaufwerke werden geteilt |

Vorgehen:

1. epgd aktualisieren, danach epg2vdr auf allen VDRs (siehe [[Installation]]).
2. Einen VDR umstellen, am besten einen ohne anstehende Timer, und die Aufnahmen im WebIf prüfen.
3. Die übrigen VDRs nacheinander in einer Aufnahmepause umstellen.

Die erste Umstellung kann einige Minuten dauern. Bei mir waren es rund 3 Minuten für knapp 3800 Aufnahmen. Bis dahin ist im WebIf noch nichts davon zu sehen.

## Wie es funktioniert

epg2vdr ermittelt, wo ein Ordner tatsächlich liegt, also Rechnername und Verzeichnis der Freigabe. Erkannt werden NFS, CIFS/SMB, Ceph, GlusterFS und SSHFS. Stimmt der Ort bei mehreren VDRs überein, gibt es einen gemeinsamen Eintrag.

Um diesen Eintrag kümmert sich immer ein VDR. Ist er aus, übernimmt ein anderer, der ebenfalls auf *automatisch* steht.

Ist ein Netzlaufwerk das Videoverzeichnis eines anderen VDR, führt nur dieser die Aufnahmen darin.

## Wenn das NAS nicht erreichbar ist

Fehlt eine Ablage, etwa weil das NAS aus ist, gelten ihre Aufnahmen nicht sofort als gelöscht. Wie lange sie erhalten bleiben, regelt:

| Einstellung | `setup.conf` | Standard |
|---|---|---|
| Aufnahmen fehlender Ablagen behalten [Tage] | `epg2vdr.MissingStorageDays` | 30, 0 = unbegrenzt |

Gezählt werden nur Tage, an denen ein laufender VDR das Fehlen bemerkt. Es geht dabei nur um die Einträge in der Datenbank, an den Dateien ändert sich nichts.

## Voraussetzungen und Grenzen

- **Gleicher Name für das NAS:** Alle VDRs müssen es gleich ansprechen. Nutzt einer den Rechnernamen und ein anderer die IP-Adresse, gilt das als verschiedener Ort. Groß-/Kleinschreibung und Domain spielen keine Rolle.
- **Gleicher Ordnername** im Videoverzeichnis auf allen VDRs, sonst bleibt es bei getrennten Einträgen.
- **scraper2vdr:** Mit dem Original fehlen auf allen VDRs außer dem zuständigen Seriendaten und Bilder für Aufnahmen, deren Serie nicht auch im EPG steht. Mein Fork behebt das.

## Branches

| epgd | epg2vdr | scraper2vdr |
|---|---|---|
| `pr/common-recordings` | `pr/common-recordings` | `pr/common-recordings` |
| `pr/vdr-tables` | `pr/missing-recording-storage` | – |

---
◀ [[Timer automatisch verteilen]] | [[Home]] | [[Fehlerstellen in Aufnahmen]] ▶

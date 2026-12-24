# epg2vdr

Das Plugin verbindet einen VDR mit der Datenbank. Es holt das EPG, übernimmt Timer-Aufträge, meldet Aufnahmen und bietet eigene Menüs am Fernseher.

## Einstellungen

*Einstellungen → Plugins → epg2vdr*. Wer die `setup.conf` bearbeitet, stoppt VDR vorher. Alle Einträge beginnen dort mit `epg2vdr.`

**Automatisches Update**

| Einstellung | `setup.conf` | Standard | Bedeutung |
|---|---|---|---|
| DVB/EPG in Datenbank eintragen | `MasterMode` | auto | Rolle als Master, siehe [unten](#master) |
| Bilder laden | `LoadImages` | ja | EPG-Bilder lokal ablegen |
| Herunterfahren verhindern, wenn EPGD aktiv | `ActiveOnEpgd` | nein | |
| Booten für geplante Updates | `ScheduleBoot` | nein | VDR startet zum EPG-Update |
| Nicht konfigurierte Kanäle 'blacklisten' | `Blacklist` | nein | kein DVB-EPG für Sender, die nicht in der `channelmap.conf` stehen |
| Erweitertes EPG in AUX speichern (für Skins) | `ExtendedEpgData2Aux` | nein | erst ab passender VDR-Version sichtbar |

**Menü**

| Einstellung | `setup.conf` | Standard | Bedeutung |
|---|---|---|---|
| Im Hauptmenü anzeigen | `ShowInMainMenu` | ja | |
| Programmübersicht ersetzen | `ReplaceScheduleMenu` | nein | statt des Programm-Menüs von VDR, braucht den MainMenuHooks-Patch |
| Timerübersicht ersetzen | `ReplaceTimerMenu` | nein | ebenso für das Timer-Menü |
| Tausche Taste OK/Blau | `XChgKeyOkBlue` | nein | OK schaltet um, Blau zeigt Informationen |
| Zeige Kanäle ohne EPG | `ShowEmptyChannels` | nein | |
| Menü beim Umschalten über 'blau' schließen | `CloseOnSwith` | nein | |
| OSD Meldung bevor umgeschaltet wird [s] | `SwTimerNotifyTime` | 0 | Vorwarnung bei Umschalt-Timern |

**Netzwerk**

| Einstellung | `setup.conf` | Standard | Bedeutung |
|---|---|---|---|
| Im Netz teilen | `ShareInWeb` | ja | VDR erscheint im WebIf und nimmt Timer-Aufträge an. Nötig für die Timer-Menüs |
| Erstelle Timer lokal | `CreateTimerLocal` | nein | am Fernseher angelegte Timer immer auf diesem VDR |
| Zentrale Aufnahmeablage (NAS) | `UseCommonRecFolder` | ja | *automatisch* nur **[Fork/MINIXJR]**, siehe [[Gemeinsame Aufnahmeordner]] |
| Tuner für Live-TV freihalten **[Fork/MINIXJR]** | `KeepLiveTuner` | nein | siehe [[Timerkonflikte]] |
| Timerkonflikte prüfen alle (min) **[Fork/MINIXJR]** | `ConflictCheckInterval` | 30 | siehe [[Timerkonflikte]] |
| Timerkonflikte nicht während der Wiedergabe melden **[Fork/MINIXJR]** | `ConflictNotWhileReplaying` | nein | siehe [[Timerkonflikte]] |
| Aufnahmen fehlender Ablagen behalten [Tage] **[Fork/MINIXJR]** | `MissingStorageDays` | 30 | siehe [[Gemeinsame Aufnahmeordner]] |
| SVDRP Interface | `NetDevice` | | Netzwerkgerät, über das der VDR angesprochen wird |
| Benutzer | `User` | | Benutzer der Weboberfläche, dessen Profil gilt. Nur mit eingeschaltetem Login |

**MySQL und Technisches**

| Einstellung | `setup.conf` | Standard |
|---|---|---|
| Host, Port | `DbHost`, `DbPort` | localhost, 3306 |
| Datenbankname | `DbName` | epg2vdr |
| Benutzer, Passwort | `DbUser`, `DbPass` | epg2vdr, epg |
| Protokollierungsstufe | `LogLevel` | 1 (0 bis 4) |

## Master

Genau ein VDR soll das DVB-EPG in die Datenbank schreiben.

| Wert | Verhalten |
|---|---|
| auto | wird Master, wenn es noch keinen gibt |
| ja | immer Master |
| nein | nie Master |

Bei *auto* kann ein anderer VDR die Rolle übernehmen, während der bisherige Master neu startet. Haben die VDRs unterschiedliche EPG-Plugins oder Einstellungen, ändern sich dadurch die Daten. Deshalb den am längsten laufenden VDR fest auf *ja* stellen und alle anderen auf *nein*. Zwei Master belasten die Datenbank und können sich gegenseitig blockieren.

## VDR-OSD-Menü

| Menü | Inhalt |
|---|---|
| Timer | Timer aller VDRs |
| Suchtimer | Suchtimer testen, ein- und ausschalten, löschen |
| Timerhistorie | Auftragshistorie |
| Timerkonflikte **[Fork/MINIXJR]** | siehe [[Timerkonflikte]] |
| Programm | was läuft jetzt, danach und zu den Zeiten der Schnellwahl |
| Doppelte Aufnahmen | mehrfach vorhandene Aufnahmen |
| Automatisches Update | geänderte Sendungen holen |
| Neu laden | das gesamte EPG neu holen |

Neue Suchtimer entstehen im WebIf. Am Fernseher lassen sie sich nicht bearbeiten.

### Tasten im Programm

| Taste | Funktion |
|---|---|
| Rot | aufnehmen oder vorhandenen Timer öffnen |
| Grün | nächster Eintrag der Schnellwahl |
| Gelb | Programm des gewählten Senders |
| Blau | umschalten |
| OK, Info | Informationen zur Sendung |
| 0 | Liste der weiteren Befehle |
| 1 | Wiederholungen suchen |
| 2 | vorhandene Aufnahmen suchen |
| 3 | Suchtimer |
| 4 | Umschalt-Timer anlegen |

### Tasten in der Timerliste

| Taste | Funktion |
|---|---|
| Rot | ein- und ausschalten |
| Grün | neuer Timer |
| Gelb | löschen |
| Blau, Info | Informationen |
| OK | bearbeiten |
| 1 | Wiederholungen suchen |

## SVDRP-Befehle

```bash
svdrpsend PLUG epg2vdr <Befehl>
```

| Befehl | Wirkung |
|---|---|
| `UPDATE` | geänderte Sendungen holen |
| `RELOAD` | EPG verwerfen und komplett neu holen |
| `TIMERJOB` | Timer-Aufträge prüfen |
| `UPDREC` | Aufnahmeliste abgleichen |
| `CHANNELS` | zentrale Kanalliste prüfen und übernehmen |
| `CHANNELSINIT [FORCE]` | zentrale Kanalliste aus den Kanälen dieses VDR anlegen, mit `FORCE` ersetzen |

---
◀ [[Einstellungen im WebIf]] | [[Home]] | [[scraper2vdr]] ▶

# epgd-Konfiguration (epgd.conf)

`/etc/epgd/epgd.conf` gilt für epgd und epghttpd. Nach einer Änderung beide neu starten. Alles, was nicht hier steht, wird im WebIf eingestellt, siehe [[Einstellungen im WebIf]].

*Standard* gilt, wenn der Eintrag fehlt. In der mitgelieferten Datei sind manche Werte anders gesetzt.

## Datenbank

| Parameter | Standard | Bedeutung |
|---|---|---|
| `DbHost` | localhost | Rechner mit MariaDB |
| `DbPort` | 3306 | Port |
| `DbName` | epg2vdr | Name der Datenbank |
| `DbUser` | epg2vdr | Benutzer |
| `DbPass` | epg | Passwort |

## EPG laden

| Parameter | Standard | mitgeliefert | Bedeutung |
|---|---|---|---|
| `DaysInAdvance` | 8 | 8 | so viele Tage im Voraus laden |
| `DaysToUpdate` | 2 | 4 | so viele bereits geladene Tage aktualisieren |
| `UpdateTime` | 6 | 12 | Abstand der Aktualisierungen in Stunden |
| `CheckInitial` | 1 | 1 | gleich nach dem Start aktualisieren |
| `UpdateThreshold` | 200 | 500 | nach so vielen DVB-Änderungen zusammenführen und VDRs benachrichtigen |

## Bilder

| Parameter | Standard | Bedeutung |
|---|---|---|
| `GetEPGImages` | 1 | Bilder zum EPG laden |
| `MaxImagesPerEvent` | 1 | höchstens so viele Bilder je Sendung |
| `EpgImageSize` | 2 | 0 = 174x130, 1 = 329x245, 2 = 525x400 |

## Serien und Filme

| Parameter | Standard | mitgeliefert | Bedeutung |
|---|---|---|---|
| `SeriesEnabled` | 1 | 1 | Episodenlisten laden |
| `SeriesUrl` | – | www.eplists.de | Server der Episodenlisten |
| `SeriesPort` | 2006 | 2006 | Port dazu |
| `ScrapEpg` | 1 | 1 | Serien- und Filmdaten zum EPG suchen |
| `ScrapRecordings` | 1 | 1 | Serien- und Filmdaten zu Aufnahmen suchen |
| `ScrapMovieDbApiKey` | – | – | eigener API-Schlüssel für themoviedb.org |

## Weboberfläche und Netz

| Parameter | Standard | Bedeutung |
|---|---|---|
| `HttpPort` | 9999 | Port der Weboberfläche |
| `HttpDevice` | alle | Netzwerkgerät, auf dem epghttpd lauscht |
| `HttpTls` | 0 | 1 = Weboberfläche per HTTPS |
| `HttpUser`, `HttpPass` | – | zusätzliche Anmeldung durch den Browser, nur mit `HttpTls` |
| `NetDevice` | erstes | Netzwerkgerät von epgd, z. B. für Wake-on-LAN |
| `HttpProxy`, `UserName`, `Password` | – | Proxy für Downloads |

## Ansichten und Fehlersuche

| Parameter | mitgeliefert | Bedeutung |
|---|---|---|
| `EpgView` | eventsview.sql | Aufbau der EPG-Texte für die VDRs |
| `EpgViewWeb` | eventsviewplain.sql | Aufbau der EPG-Texte für das WebIf |
| `TheTvDBView` | thetvdbview.sql | Sicht auf die Seriendaten |
| `CachePath` | /var/cache/epgd | Ablage für zwischengespeicherte Dateien, gilt nur, wenn im WebIf kein Cache-Verzeichnis eingetragen ist |
| `XmlStoreToFs` | 0 | geladene XML-Dateien aufheben |
| `SeriesStoreToFs` | 0 | geladene Episodenlisten aufheben |

Wer eine eigene Ansicht möchte, legt sie unter **anderem Namen** an. Die mitgelieferten Dateien können bei einem Update überschrieben werden.

## Kommandozeile

| Option | epgd | epghttpd | Bedeutung |
|---|---|---|---|
| `-n` | ja | ja | im Vordergrund laufen |
| `-t` | ja | ja | Log auf die Konsole |
| `-c <Ordner>` | ja | ja | Konfigurationsordner |
| `-p <Ordner>` | ja | – | Ordner der epgd-Plugins |
| `-w <Ordner>` | – | ja | Ordner der Weboberfläche |
| `-l <Stufe>` | ja | ja | Umfang der Log-Ausgaben |
| `-v` | ja | ja | Version anzeigen |

---
◀ [[Ersteinrichtung]] | [[Home]] | [[Senderzuordnung und EPG-Merge]] ▶

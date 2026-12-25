# Senderzuordnung und EPG-Merge

epgd kennt zwei Quellen für das Programm: den DVB-Stream und externe Anbieter. In `/etc/epgd/channelmap.conf` steht, welcher Sender sein EPG woher bekommt und wie beides zusammengeführt wird.

## channelmap.conf

```
<Quelle>:<ID beim Anbieter>[:<merge>[:<vps>]] = <Kanal-ID>[,<Kanal-ID>…]
```

| Teil | Bedeutung |
|---|---|
| Quelle | Name des Anbieters oder `vdr` für reines DVB-EPG |
| ID beim Anbieter | Senderkennung des Anbieters, `000` bei `vdr` |
| merge | Rolle des Anbieters, siehe unten. Standard 1, bei `vdr` 0 |
| vps | VPS-Zeiten verwenden: `1`/`y` oder `0`/`n`, Standard 0 |
| Kanal-ID | Kanal-ID von VDR, z. B. `S19.2E-1-1019-10301` |

Beispiel:

```
vdr:000:0:0 = S19.2E-1-1066-28656     // nur DVB-EPG
tvm:1       = S19.2E-1-1019-10301     // Anbieter tvm, führend
```

Sender, die hier nicht stehen, bekommen kein EPG von epgd. Ist in epg2vdr *Nicht konfigurierte Kanäle 'blacklisten'* eingeschaltet, sperrt das Plugin für sie auch das DVB-EPG.

## Im WebIf bearbeiten

Ab epgd 1.4.38 lassen sich die Quellen auch unter *Einstellungen → Kanäle* ändern: Das Stift-Symbol eines Kanals öffnet die Zuordnung mit Quelle, ID beim Anbieter, merge und VPS. *Ohne EPG-Quelle* zeigt nur die Kanäle ohne Zuordnung.

- Original bleibt die `channelmap.conf`. Beim Speichern ändern sich nur die Zeilen der bearbeiteten Kanäle, die vorherige Fassung bleibt als `channelmap.conf.bak` erhalten.
- epgd lädt die Sendungen der geänderten Quellen danach neu, ein Neustart ist nicht nötig.
- Wird ein Kanal aus der zentralen Kanalliste entfernt, werden seine Zeilen mit `//-` auskommentiert und bei seiner Rückkehr wieder aktiviert.

## Wie zusammengeführt wird

Für die nächsten **72 Stunden** führt epgd die Sendungen beider Quellen zusammen:

- Startzeit, Dauer und VPS-Kennung kommen aus dem DVB-Stream, Texte, Bilder und Bewertungen vom Anbieter.
- Die Startzeiten dürfen bis zu 20 Minuten voneinander abweichen, abhängig von Titel und Dauer.
- Passt nichts zusammen, etwa bei kurzfristigen Programmänderungen, wird die DVB-Sendung angezeigt.

Bildformat und Tonspuren liefert nur der DVB-Stream. Sie fehlen daher bei Sendungen, die nur vom Anbieter kommen, also vor allem jenseits der 72 Stunden.

## Rolle eines Anbieters

| merge | Rolle |
|:---:|---|
| 0 | kein Abgleich mit dem DVB-Stream, es erscheinen nur die Sendungen des Anbieters |
| 1 | führender Anbieter |
| 2 | Rückfall: wird verwendet, wenn der führende Anbieter schlechtere Daten liefert, z. B. keine passende Sendung oder kein Bild |
| 3 | wie 2, zusätzlich ersetzen seine Bilder die des führenden Anbieters |

Jeder Anbieter kann auf jedem Sender eine andere Rolle haben. Beispiel mit Texten von `tvm` und Bildern von einem zweiten Anbieter:

```
tvm:1     = S19.2E-1-1019-10301
xyz:373:3 = S19.2E-1-1019-10301
```

Wird der merge-Wert einer Zeile geändert, lädt epgd die Sendungen dieses Anbieters für den Sender neu.

### DVB-EPG eines Senders ausblenden

Soll ein Sender nur das EPG des Plugins zeigen, bekommt dieses **merge 0**, im WebIf *0 – kein Merge*:

```
sngtv:50:0 = S19.2E-1-1078-28676
```

- Eine zusätzliche Zeile mit der Quelle `vdr` ist nicht nötig. Der merge-Wert einer `vdr`-Zeile hat keine Wirkung, es zählt nur der des Plugins.
- Die DVB-Sendungen werden weiter gespeichert, aber nicht angezeigt und nicht von Suchtimern benutzt.
- Wird ein Sender von merge 1 auf 0 umgestellt, bleiben die schon zusammengeführten DVB-Sendungen der nächsten 72 Stunden sichtbar, bis sie vorbei sind.
- Bildformat, Tonspuren und die Startzeiten aus dem DVB-Stream fehlen dann.

## Kontrolle

- Unter *Einstellungen → Kanäle* stehen rechts die Quellen jedes Senders mit ihrem merge-Wert. Achtung: Das erste Öffnen dieser Seite legt die [[Zentrale Kanalliste]] an.
- Die Detailansicht einer Sendung nennt die Quelle, z. B. *DVB/TVM* für eine zusammengeführte Sendung.

---
◀ [[epgd-Konfiguration]] | [[Home]] | [[Weboberfläche]] ▶

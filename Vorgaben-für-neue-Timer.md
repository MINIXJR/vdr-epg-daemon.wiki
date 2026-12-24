# Vorgaben für neue Timer

> **[Fork/MINIXJR] Nur in meinen Forks.** Im Original gibt es das Wecken nur mit festem Standard von 48 Stunden und nur je Timer einstellbar.

Priorität, Lebensdauer und Weckzeit neuer Timer lassen sich im WebIf vorgeben.

## Priorität und Lebensdauer

*Einstellungen → Profil*, jeweils 0 bis 99. Die Vorgaben gelten für den angemeldeten Benutzer und erscheinen beim Anlegen von Timern und Suchtimern im Dialog. Dort können sie geändert werden.

Bleibt ein Feld leer, gilt der Standardwert des aufnehmenden VDR. Bestehende Timer und Suchtimer ändern sich nicht.

## Weckzeit

*Einstellungen → System → VDR zur Übernahme von Timern wecken (Std. vorher, 0 = aus)*, Standard 48.

Hat ein ausgeschalteter VDR einen Timer noch nicht übernommen, weckt ihn epgd per Wake-on-LAN, sobald der Timer in weniger als dieser Zahl von Stunden beginnt. Die Einstellung gilt für alle Benutzer.

Einzelne Timer und Suchtimer können einen eigenen Wert haben (*Wecken* im Dialog). Ist das Feld leer, gilt die Einstellung. Bei einem Suchtimer wirkt der Wert auf Timer, die er ab dann neu anlegt.

Zu beachten:

- Geweckt wird nur zur **Übernahme**. Zur Aufnahme muss sich der VDR über seinen eigenen Mechanismus wecken.
- Dafür muss die MAC-Adresse des VDR bekannt sein.
- Umschalt-Timer und Timer, die noch keinem VDR zugeteilt sind (*Auto*), wecken niemanden.

## Branches

| epgd | epg2vdr |
|---|---|
| `pr/webif-timer-defaults` | – |

---
◀ [[Fehlerstellen in Aufnahmen]] | [[Home]] | [[Fehlerbehebung]] ▶

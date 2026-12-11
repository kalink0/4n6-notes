---
title: "LNK - JumpLists"
status: reviewed
completed: 2026-10-19
authors: [kalink0 (Marco Neumann)]
reviewers: [dugeonlady]
reviewed: 2026-11-02
topics: [file-access, program-execution]
---

# LNK - JumpLists

## Bedeutung

JumpLists werden seit Windows 7 im Betriebssystem verwendet. JumpLists zeigen dem Benutzer zuletzt geöffnete Dateien und zuletzt verwendete Programme zum Beispiel im Startmenü an. Die Funktionalität dient der Verbesserung der Benutzerfreundlichkeit. Das Anlegen der Einträge wird vom Betriebssystem automatisch durchgeführt anhand der Aktionen des Benutzers.

Ein Benutzer kann auch selbst Einträge an z.B. das Startmenü "anpinnen" - diese Funktion dient auch der Benutzerfreundlichkeit und die Ablage erfolgt ebenfalls in JumpLists. Man kann diese Funktion als setzen von "Favoriten" bezeichnen. Sowohl bei den manuell erstellten als auch bei den automatisch generierten Einträgen werden die Zeitstempel des letzten Zugriffs und die Anzahl der Zugriffe gespeichert.

Aus digitalforensischer Sicht bedeutet die Existenz von Jumplists folgendes:

1. Bei den automatisch generierten Einträgen:
    1. Der Nutzeraccount hat zum angegeben Zeitpunkt (Zuletzt zugegriffen) zuletzt die angegebene Zieldatei (gemäß dem Dateinamen) aufgerufen/gestartet.
    2. Der Nutzeraccount hat zum angegeben Zeitpunkt (Erstelldatum) die Datei/das Programm zum ersten Mal aufgerufen. Das System hat somit den Eintrag erstellt.
2. Bei den manuell angelegten Einträgen:
    1. Der Nutzeraccount hat zum angegeben Zeitpunkt (Zuletzt zugegriffen) zuletzt die angegebene Zieldatei (gemäß dem Dateinamen) aufgerufen/gestartet.
    2. Der Nutzeraccount hat zum angegeben Zeitpunkt (Erstelldatum) die Datei/das Programm aktiv "angepinnt". Dies kann auch im Zuge einer Programminstallation durchgeführt werden.

## Spezifische Kurzinformation

1. JumpLists werden Apps zugeordnet, welche per AppID identifiziert werden können (Listen siehe unten) - eine AppID gibt an, in welchem Kontext die JumpList vorliegt und gibt daher Auskunft darüber, wie der Nutzeraccount die Aktion durchgeführt hat.
2. Die Anzahl der Aufrufe (Interaction Count) ist nach derzeitigem Stand nicht genau erklärbar/nachvollziehbar und daher ist der Wert mit Vorsicht zu behandeln.
3. Ablageort:  
   **`%AppData%\Microsoft\Windows\Recent\AutomaticDestinations`**  
   **`%AppData%\Microsoft\Windows\Recent\CustomDestinations`**

## Referenzen

2025-01: <https://www.cybertriage.com/blog/what-is-jump-list-cache/>

2025-01: <https://www.cybertriage.com/blog/jump-list-forensics-2025/>

2025-01: <https://windowsir.blogspot.com/2025/01/artifacts-jump-lists.html>

2020-09: <https://dfir.pubpub.org/pub/wfuxlu9v/release/1>

2020-02: <https://cloud.google.com/blog/topics/threat-intelligence/the-missing-lnk-correlating-user-search-lnk-files/>

2016-02: <https://binaryforay.blogspot.com/2016/02/jump-lists-in-depth-understand-format.html>

2010-06: <http://computerforensics.parsonage.co.uk/downloads/TheMeaningofLIFE.pdf>

#### JumpList IDs:

<https://forensics.wiki/list_of_jump_list_ids/>

<https://github.com/EricZimmerman/JumpList/blob/master/JumpList/Resources/AppIDs.txt>

## Tools

### Kern-Tools

DLEAPP (Parser: Jump Lists, LNK) - <https://github.com/abrignoni/DLEAPP>

Dissect (Plugin: jumplist, lnk) - <https://docs.dissect.tools/>

Velociraptor (Artefakte: Windows.Forensics.JumpLists, Windows.Forensics.Lnk) - <https://docs.velociraptor.app/>

JLECmd - <https://ericzimmerman.github.io/>

JumpList Explorer - <https://ericzimmerman.github.io/>

LECmd - <https://ericzimmerman.github.io/>

TRACE - <https://github.com/Gadzhovski/TRACE-Forensic-Toolkit>

### Weitere Tools

artemis - <https://github.com/puffycid/artemis>

Jumplist-Browser - <https://github.com/kacos2000/Jumplist-Browser>

JumpList_Lnk_Parser - <https://github.com/salehmuhaysin/JumpList_Lnk_Parser>

JumpListsView - <https://www.nirsoft.net/utils/jump_lists_view.html>

juntei (parse-file lnk, parse-file jump-lists) - <https://github.com/Yamato-Security/juntei>

Plaso (Parser: lnk, olecf_automatic_destinations, custom_destinations) - <https://github.com/log2timeline/plaso>

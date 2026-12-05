---
title: "Windows Search Index"
status: reviewed
completed: 2026-10-19
authors: [kalink0 (Marco Neumann)]
reviewers: [dugeonlady]
reviewed: 2026-12-05
topics: [file-existence]
---

# Windows Search Index

## Bedeutung

Der Windows Search Index ist ein Index der vom Windows Search Dienst gefüllt wird. Es sollen hierbei die Dateien in den festgelegten Orten (standardmäßig das Benutzerprofil und das Startmenü) indiziert werden um dem Nutzer eine einfache und schnelle Suche im System zu ermöglichen. Neben Dateien und Ordnern werden auch weitere Daten indiziert, wie z.B. Outlook E-Mail Daten.

Aus digitalforensischer Sicht bedeuten Einträge zu Dateien und Ordner im Windows Search Index, dass diese zum Zeitpunkt der letzten Änderung des Eintrags im Index auf dem System unter dem angegebenen Pfad und dem Dateinamen vorgelegen haben müssen.

## Spezifische Kurzinformation

1. Verfügbarkeit: Bis Windows 10 in ESE-Datenbank, ab Windows 11 in 2 Sqlite-Datenbanken
2. Voraussetzungen: Standardmäßige Indizierung von Benutzerprofil (ohne AppData) und Startmenü; auf Windows Server standardmäßig nicht aktiv
3. Besonderheiten und Fallstricke: Enthält auch Daten zu anderen Artefakten (z.B. Windows Timeline). Enthält auch Auszüge aus Dateiinhalten sowie den Browserverlauf von Internet Explorer und Edge. Gelöschte Einträge können in der Datenbank verbleiben
4. Ablageort:  
   Windows XP: **`C:\Documents and Settings\All Users\Application Data\Microsoft\Search\Data\Applications\Windows\Windows.edb`**  
   Windows Vista - Windows 10: **`C:\ProgramData\Microsoft\Search\Data\Applications\Windows\Windows.edb`**  
   Ab Windows 11: **`C:\ProgramData\Microsoft\Search\Data\Applications\Windows\Windows.db*`**  
   Ab Windows 11: **`C:\ProgramData\Microsoft\Search\Data\Applications\Windows\Windows-gather.db*`**

## Referenzen

2023-04: <https://levelblue.com/blogs/strozfriedberg/windows-search-index-the-forensic-artifact-youve-been-searching-for>

2020-05: <https://www.forensicfocus.com/articles/windows-search-forensics/>

## Tools

### Kern-Tools

DLEAPP (Parser: Windows Search Index, Windows 11 Search Index) - <https://github.com/abrignoni/DLEAPP>

Dissect (Plugin: search) - <https://docs.dissect.tools/>

SQLECmd (Maps: Windows_Search_Index_Windows_db, Windows_Search_Index_Windows_gather_db) - <https://ericzimmerman.github.io/>

### Weitere Tools

artemis - <https://github.com/puffycid/artemis>

Search Index DB Reporter - <https://github.com/strozfriedberg/sidr>

WinSearchDBAnalyzer (bis Windows 10) - <https://github.com/moaistory/WinSearchDBAnalyzer>

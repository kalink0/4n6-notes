---
title: "Windows Search Index"
status: reviewed
completed: 2026-10-26
authors: [kalink0 (Marco Neumann)]
translation: human
translation_of: de
reviewers: [dugeonlady]
reviewed: 2026-12-05
topics: [file-existence]
---

# Windows Search Index

## Meaning

The Windows Search Index is an index populated by the Windows Search service. The files in the selected locations (by default the user profile and the Start menu) are indexed in order to enable the user to search the system easily and quickly. Besides files and folders, further data is also indexed, such as Outlook email data.

From a digital forensics perspective, entries for files and folders in the Windows Search Index show that they must have been present on the system under the given path and file name at the time of the last change to this entry in the index.

## Key facts

1. Availability: Up to Windows 10 data is stored in an ESE database, starting with Windows 11 in 2 SQLite databases
2. Prerequisites: Indexed by default: user profile (without AppData) and Start menu; not active by default on Windows Server
3. Particularities and Pitfalls: Also contains data on other artifacts (e.g. Windows Timeline). Also contains excerpts of file contents as well as the browser history of Internet Explorer and Edge. Deleted entries can remain in the database
4. Location:  
   Windows XP: **`C:\Documents and Settings\All Users\Application Data\Microsoft\Search\Data\Applications\Windows\Windows.edb`**  
   Windows Vista - Windows 10: **`C:\ProgramData\Microsoft\Search\Data\Applications\Windows\Windows.edb`**  
   From Windows 11: **`C:\ProgramData\Microsoft\Search\Data\Applications\Windows\Windows.db*`**  
   From Windows 11: **`C:\ProgramData\Microsoft\Search\Data\Applications\Windows\Windows-gather.db*`**

## References

2023-04: <https://levelblue.com/blogs/strozfriedberg/windows-search-index-the-forensic-artifact-youve-been-searching-for>

2020-05: <https://www.forensicfocus.com/articles/windows-search-forensics/>

## Tools

### Core tools

DLEAPP (parser: Windows Search Index, Windows 11 Search Index) - <https://github.com/abrignoni/DLEAPP>

Dissect (plugin: search) - <https://docs.dissect.tools/>

SQLECmd (Maps: Windows_Search_Index_Windows_db, Windows_Search_Index_Windows_gather_db) - <https://ericzimmerman.github.io/>

### Other tools

artemis - <https://github.com/puffycid/artemis>

Search Index DB Reporter - <https://github.com/strozfriedberg/sidr>

WinSearchDBAnalyzer (up to Windows 10) - <https://github.com/moaistory/WinSearchDBAnalyzer>

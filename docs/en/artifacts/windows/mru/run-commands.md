---
title: "MRU - RunMRU"
status: reviewed
completed: 2026-10-26
authors: [kalink0 (Marco Neumann)]
translation: human
translation_of: de
reviewers: [dugeonlady]
reviewed: 2026-12-12
topics: [commands-input]
---

# MRU - RunMRU

## Meaning

The Windows operating system keeps several so-called MRU (Most Recently Used) lists. Per user account, these generally store recently opened or saved files, recently executed commands and recently opened folders.

The purpose of the MRU lists is to give users a smoother experience, for example by showing the user their recently opened files.

From a digital forensics perspective, entries in the Run commands MRU show that the listed commands were executed in the context of the user account in the operating system's "Run" dialog, in the order of the respective last execution.

## Key facts

1. Not written if tracking of app launches is disabled in the privacy settings
2. Values a to z, a maximum of 26 entries; a command that is executed again only moves up in the list
3. Ordered via `MRUList`; the last write time of the key only belongs to the newest entry
4. Commands that cannot be executed (e.g. non-existent file) are not entered
5. Locations:  
   **`HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\RunMRU`**

## References

2026-03: <https://www.cybertriage.com/blog/how-to-investigate-runmru-2025/>

2022-09: <https://www.magnetforensics.com/blog/what-is-mru-most-recently-used/>

## Tools

### Core tools

DLEAPP (parser: Run Dialog MRU) - <https://github.com/abrignoni/DLEAPP>

Dissect (plugin: mru.run) - <https://docs.dissect.tools/>

Velociraptor (artifact: Windows.Timeline.Registry.RunMRU) - <https://docs.velociraptor.app/>

Registry Explorer (RunMRU Bookmark) - <https://ericzimmerman.github.io/>

TRACE - <https://github.com/Gadzhovski/TRACE-Forensic-Toolkit>

### Other tools

juntei (parse-registry mru) - <https://github.com/Yamato-Security/juntei>

regipy (plugin: runmru) - <https://github.com/mkorman90/regipy>

RegRipper (runmru) - <https://github.com/keydet89/RegRipper4.0>

---
title: "ShimCache - AppCompatCache"
status: reviewed
completed: 2026-10-26
authors: [kalink0 (Marco Neumann)]
translation: human
translation_of: de
reviewers: [dugeonlady]
reviewed: 2026-12-05
topics: [program-execution, file-existence]
---

# ShimCache - AppCompatCache

## Meaning

The ShimCache is a feature in Windows systems that ensures older programs can run on the latest Windows systems.

The file path, the file name, the file size (Windows XP/Server 2003 only) and the last modification date are stored.

From a digital forensics perspective, entries in the ShimCache show that:

1. If the field "Is Executed" is true: the file with the given name was executed on the system under the given path
2. If the field "Is Executed" is false: the file with the given name was located at the given path

This artifact does not allow a conlcusion about the exact execution time - but it does allow one about the chronological order of events.

## Key facts

1. Updated/new ShimCaches are only written to the registry when the system is restarted/shut down
2. The ShimCache contains up to 1024 entries
3. The field "Is Executed" only exists from Windows Vista
4. Location (registry):  
   Windows XP: **`HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\AppCompatibility\AppCompatCache`**  
   Starting with Windows Vista: **`HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\AppCompatCache\AppCompatCache`**

## References

2024-10: <https://www.magnetforensics.com/blog/shimcache-vs-amcache-key-windows-forensic-artifacts/>

2024-08: <https://nullsec.us/windows-10-11-appcompatcache-deep-dive/>

2015-06: <https://cloud.google.com/blog/topics/threat-intelligence/caching-out-the-val/>

## Tools

### Core tools

DLEAPP (parser: AppCompatCache (Shimcache)) - <https://github.com/abrignoni/DLEAPP>

Dissect (plugin: shimcache) - <https://docs.dissect.tools/en/stable/plugins/shimcache.html>

Velociraptor (artifact: Windows.Registry.AppCompatCache) - <https://docs.velociraptor.app/>

AppCompatCacheParser - <https://ericzimmerman.github.io/>

Registry Explorer (plugin: AppCompatCache) - <https://ericzimmerman.github.io/>

TRACE - <https://github.com/Gadzhovski/TRACE-Forensic-Toolkit>

### Other tools

artemis - <https://github.com/puffycid/artemis>

juntei (parse-registry shimcache) - <https://github.com/Yamato-Security/juntei>

Plaso (parser: appcompatcache) - <https://github.com/log2timeline/plaso>

regipy (plugin: shimcache) - <https://github.com/mkorman90/regipy>

RegRipper (plugin: appcompatcache) - <https://github.com/keydet89/RegRipper4.0>

ShimCacheParser - <https://github.com/mandiant/ShimCacheParser> (old versions only)

Volatility 3 (plugin: windows.shimcachemem, from memory) - <https://github.com/volatilityfoundation/volatility3>

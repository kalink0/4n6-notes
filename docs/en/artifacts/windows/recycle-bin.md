---
title: "Recycle Bin"
status: reviewed
completed: 2026-10-26
authors: [kalink0 (Marco Neumann)]
translation: human
translation_of: de
reviewers: [dugeonlady]
reviewed: 2026-11-29
topics: [file-existence]
---

# Recycle Bin

## Meaning

The Recycle Bin contains files deleted by the user. These files can be restored by the user. The Recycle Bin contains metadata on the files such as the deleting user, previous file path, timestamps of the file and time of deletion of the file. For the user, the SID of the deleting user account of a file is stored.

From a digital forensics perspective, the files in the Recycle Bin show that the user account with the stored SID actively deleted a certain file at the time of deletion.

## Key facts

1. Availability: From Windows Vista; one Recycle Bin per drive
2. Format and structure: For each deleted file, one $I file (metadata) and one $R file (content)
3. Timestamps: Time of deletion in UTC
4. Particularities and pitfalls:
    - For the FAT32 file system, no reference to the user account is stored
    - When restoring, only the $R file is removed, the $I file is retained
    - Deleting via Shift+Del, PowerShell or CMD leaves no traces in the Recycle Bin
7. Location:  
   NTFS: **`{DRIVE}:\$Recycle.Bin\{USER_SID}`**  
   FAT32: **`{DRIVE}:\$Recycle.Bin`**

## References

2026-09: <https://www.it-connect.tech/windows-forensics-part-9-what-the-recycle-bin-can-reveal/>

2026-09: <https://www.magnetforensics.com/blog/artifact-profile-recycle-bin/>

2025-01: <https://bebinary4n6.blogspot.com/2025/01/windows-recycle-bin-known-and-unknown.html>

## Tools

### Core tools

DLEAPP (parser: Recycle Bin) - <https://github.com/abrignoni/DLEAPP>

Dissect (plugin: recyclebin) - <https://docs.dissect.tools/en/stable/plugins/recyclebin.html>

Velociraptor (artifact: Windows.Forensics.RecycleBin) - <https://docs.velociraptor.app/>

RBCmd - <https://ericzimmerman.github.io/>

TRACE - <https://github.com/Gadzhovski/TRACE-Forensic-Toolkit>

### Other tools

artemis - <https://github.com/puffycid/artemis>

Plaso (parser: recycle_bin, recycle_bin_info2) - <https://github.com/log2timeline/plaso>

Rifiuti2 - <https://abelcheung.github.io/rifiuti2/>

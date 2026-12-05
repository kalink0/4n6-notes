---
title: "Shellbags"
status: reviewed
completed: 2026-10-26
authors: [kalink0 (Marco Neumann)]
translation: human
translation_of: de
reviewers: [dugeonlady]
reviewed: 2026-12-05
topics: [file-access]
---

# Shellbags

## Meaning

Shellbags are used in modern Windows systems (starting with Windows XP) to store the view preferences for folders visited by the user account. The goal is to display the folder structure the way the user account prefers. Data such as folder names and date of access are stored.

From a digital forensics perspective, stored shellbags show that the user account actively navigated the folder structure via Windows Explorer (including Open/Save dialogs in apps) at the given time. It cannot be said what was/is stored in files or whether they were opened by the user account. It cannot be said by which route a folder was navigated to. It can be said that at the time of navigation the folder name matched the data in the shellbags.

## Key facts

1. Only folders opened with Windows Explorer (including Open/Save dialogs in apps) end up in the shellbags
2. Shellbags are retained even if the actual file path no longer exists (deletion, removal of external storage)
3. Starting with Windows 11 22H2, archives (ZIP, 7-ZIP, RAR, TAR, GZIP) are also supported
4. Windows Store apps may additionally create shellbags. These are stored in separate User.dat and UserClasses.dat in the respective Windows app directory structure
5. Locations (registry):  
   Up to Windows XP, NTUSER.dat: **`HKCU\Software\Microsoft\Windows\ShellNoRoam\BagMRU`**  
   Up to Windows XP, NTUSER.dat: **`HKCU\Software\Microsoft\Windows\ShellNoRoam\Bags`**  
   Up to Windows XP, NTUSER.dat: **`HKCU\Software\Microsoft\Windows\Shell\BagMRU`**  
   Up to Windows XP, NTUSER.dat: **`HKCU\Software\Microsoft\Windows\Shell\Bags`**  
   From Windows Vista, NTUSER.dat: **`HKCU\Software\Microsoft\Windows\Shell\BagMRU`**  
   From Windows Vista, NTUSER.dat: **`HKCU\Software\Microsoft\Windows\Shell\Bags`**  
   From Windows Vista, UsrClass.dat: **`HKCU\Software\Classes\Local Settings\Software\Microsoft\Windows\Shell\BagMRU`**  
   From Windows Vista, UsrClass.dat: **`HKCU\Software\Classes\Local Settings\Software\Microsoft\Windows\Shell\Bags`**  
   Store apps: **`%USERPROFILE%\AppData\Local\Packages\{PACKAGE}\SystemAppData\Helium\User.dat`**  
   Store apps: **`%USERPROFILE%\AppData\Local\Packages\{PACKAGE}\SystemAppData\Helium\UserClasses.dat`**

## References

2026-03: <https://www.cybertriage.com/blog/shellbags-forensic-analysis-2025/>

2025-02: <https://www.ilyakobzar.com/p/revisiting-shellbags-in-windows-11>

2014-08: <https://www.magnetforensics.com/blog/forensic-analysis-of-windows-shellbags/>

2014-04: <https://www.sans.org/white-papers/34545>

## Tools

### Core tools

DLEAPP (parser: ShellBags) - <https://github.com/abrignoni/DLEAPP>

Dissect (plugin: shellbags) - <https://docs.dissect.tools/en/stable/plugins/shellbags.html>

Velociraptor (artifact: Windows.Forensics.Shellbags) - <https://docs.velociraptor.app/>

SBECmd - <https://ericzimmerman.github.io/>

Shellbag Explorer - <https://ericzimmerman.github.io/>

TRACE - <https://github.com/Gadzhovski/TRACE-Forensic-Toolkit>

### Other tools

artemis - <https://github.com/puffycid/artemis>

juntei (parse-registry shell-bags) - <https://github.com/Yamato-Security/juntei>

Plaso (parser: bagmru) - <https://github.com/log2timeline/plaso>

regipy (plugin: ntuser_shellbag_plugin, usrclass_shellbag_plugin) - <https://github.com/mkorman90/regipy>

RegRipper (plugin: shellbags) - <https://github.com/keydet89/RegRipper4.0>

ShellBags View - <https://www.nirsoft.net/utils/shell_bags_view.html>

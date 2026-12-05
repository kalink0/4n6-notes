---
title: "SRUM - System Resource Utilization Monitor"
status: reviewed
completed: 2026-10-26
authors: [kalink0 (Marco Neumann)]
translation: human
translation_of: de
reviewers: [dugeonlady]
reviewed: 2026-12-05
topics: [program-execution, network]
---

# SRUM - System Resource Utilization Monitor

## Meaning

The System Resource Utilization Monitor is a feature in modern Windows operating systems. It serves to monitor information on executed programs and their resource usage. Among other things, information on network usage (amount of data sent / received, networks used, network adapters used), system usage (file path, CPU usage, amount of data read / written) and the executing user account is stored.

From a digital forensics perspective, SRUM entries provide information about executed programs, their resource consumption and which user account executed the program. The accuracy of the execution is 60 minutes by default. A listed program was therefore active with the given data in this timeframe and under the user account. For the timeframe, the used resources (e.g. amount of data uploaded) are given.

## Key facts

1. Availability: starting with Windows 8
2. Retention: about 30 - 60 days.
3. Particularities and pitfalls: The timeframe for creating entries is 60 minutes by default - a more precise statement about resource usage is therefore not possible. Information is NOT written to the database IMMEDIATELY - data not yet written is held in the registry. The registry serves as temporary storage.
4. Location:  
   Temporary (registry): **`HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\SRUM`**  
   Persisted: **`C:\Windows\System32\sru\SRUDB.dat`**

## References

2026-09: <https://www.it-connect.tech/windows-forensics-part-12-analyzing-srum/>

2026-02: <https://www.cyberengage.org/post/unpacking-srum-the-digital-forensics-goldmine-in-windows>

2022-10: <https://www.magnetforensics.com/blog/srum-forensic-analysis-of-windows-system-resource-utilization-monitor/>

2019-12: <https://docs.velociraptor.app/blog/2019/2019-12-31_digging-into-the-system-resource-usage-monitor-srum-afbadb1a375/>

## Tools

### Core tools

DLEAPP (parser: SRUM) - <https://github.com/abrignoni/DLEAPP>

Dissect (plugin: sru) - <https://docs.dissect.tools/en/stable/plugins/sru.html>

Velociraptor (artifact: Windows.Forensics.SRUM) - <https://docs.velociraptor.app/>

SrumECmd - <https://ericzimmerman.github.io/>

TRACE - <https://github.com/Gadzhovski/TRACE-Forensic-Toolkit>

### Other tools

artemis - <https://github.com/puffycid/artemis>

juntei (parse-ese srum) - <https://github.com/Yamato-Security/juntei>

Plaso (parser: srum) - <https://github.com/log2timeline/plaso>

Srum dump - <https://github.com/MarkBaggett/srum-dump>

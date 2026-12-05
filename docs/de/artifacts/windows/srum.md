---
title: "SRUM - System Resource Utilization Monitor"
status: reviewed
completed: 2026-10-20
authors: [kalink0 (Marco Neumann)]
reviewers: [dugeonlady]
reviewed: 2026-12-05
topics: [program-execution, network]
---

# SRUM - System Resource Utilization Monitor

## Bedeutung

Der System Resource Utilization Monitor ist ein Feature in modernen Windows Betriebssystemen. Es dient dazu Informationen zu ausgeführten Programmen und deren Ressourcennutzung zu überwachen. Es werden mitunter Informationen zur Netzwerknutzung (Datenmenge, verwendete Netzwerke, verwendete Netzwerkadapter), Systemnutzung (Dateipfad, CPU-Nutzung, Datenmenge) und verwendetes Nutzerkonto gespeichert.

Aus digitalforensischer Sicht geben Einträge des SRUM Aufschluss über ausgeführte Programme, deren Ressourcenverbrauch und welches Nutzerkonto das Programm ausgeführt hat. Die Genauigkeit der Ausführung liegt bei standardmäßig 60 Minuten. Ein aufgeführtes Programm ist daher mit den angegebenen Daten in diesem Zeitraum und unter dem Nutzerkonto aktiv gewesen. Für das Zeitfenster werden die genutzten Ressourcen (z.B. hochgeladene Datenmenge) angegeben.

## Spezifische Kurzinformation

1. Verfügbarkeit: ab Windows 8
2. Aufbewahrung: etwa 30 - 60 Tage.
3. Besonderheiten und Fallstricke: Zeitfenster für das Erstellen von Einträgen liegt bei standardmäßig 60 Minuten - eine genauere Aussage über die Ressourcennutzung ist daher nicht möglich. Informationen werden NICHT SOFORT in die Datenbank geschrieben - es liegen noch nicht geschriebene Daten in der Registry vor. Die Registry dient als temporärer Speicher.
4. Ablageort:  
   Temporär (Registry): **`HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\SRUM`**  
   Persistiert: **`C:\Windows\System32\sru\SRUDB.dat`**

## Referenzen

2026-09: <https://www.it-connect.tech/windows-forensics-part-12-analyzing-srum/>

2026-02: <https://www.cyberengage.org/post/unpacking-srum-the-digital-forensics-goldmine-in-windows>

2022-10: <https://www.magnetforensics.com/blog/srum-forensic-analysis-of-windows-system-resource-utilization-monitor/>

2019-12: <https://docs.velociraptor.app/blog/2019/2019-12-31_digging-into-the-system-resource-usage-monitor-srum-afbadb1a375/>

## Tools

### Kern-Tools

DLEAPP (Parser: SRUM) - <https://github.com/abrignoni/DLEAPP>

Dissect (Plugin: sru) - <https://docs.dissect.tools/en/stable/plugins/sru.html>

Velociraptor (Artefakt: Windows.Forensics.SRUM) - <https://docs.velociraptor.app/>

SrumECmd - <https://ericzimmerman.github.io/>

TRACE - <https://github.com/Gadzhovski/TRACE-Forensic-Toolkit>

### Weitere Tools

artemis - <https://github.com/puffycid/artemis>

juntei (parse-ese srum) - <https://github.com/Yamato-Security/juntei>

Plaso (Parser: srum) - <https://github.com/log2timeline/plaso>

Srum dump - <https://github.com/MarkBaggett/srum-dump>

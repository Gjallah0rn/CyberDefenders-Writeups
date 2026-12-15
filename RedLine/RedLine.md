# RedLine

**Platform: CyberDefenders** | **Type: Memory Forensics** | **Difficulty: Easy** | **Date: 12/13/2024**

## Scenario
- Employ Volatility to analyze a memory dump, identifying suspicious processes, network IOCs, memory protections, and attacker's command-and-control infrastructure

## Tools
- Volatility | Strings | grep

## Walkthrough
### Q1: What is the name of the suspicious process?
**Method: I always start with windows.malfind to find malicious proccesses that inject code**

**Command/Filter: Vol -f MemoryDump.mem windows.malfind**

**Finding: Found oneetx.exe with PAGE_READ_READWRITE**

![windows.malfind output](images/Selection_001.png)

## Attack Timeline

## MITRE ATT&CK Mapping
| Tactic | Technique | Evidence |
|---|---|---|

## IOCs

## Lessons Learned & Detection Ideas

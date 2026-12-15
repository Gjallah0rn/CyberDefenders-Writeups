# RedLine

**Platform: CyberDefenders** | **Type: Memory Forensics** | **Difficulty: Easy** | **Date: 12/13/2024**

## Scenario
- Employ Volatility to analyze a memory dump, identifying suspicious processes, network IOCs, memory protections, and the attacker's command-and-control infrastructure.

## Tools
- Volatility | Strings | grep

## Walkthrough
### Q1: What is the name of the suspicious process?
**Method:** I always start with `windows.malfind` to find malicious processes that inject code. You could start with `windows.psscan` and `windows.pslist` and use `comm` on the outputs.

**Command/Filter:** `Vol -f MemoryDump.mem windows.malfind`

**Finding:** Found `oneetx.exe` with `PAGE_READ_READWRITE` that starts with an `MZ` header, usually an indicator of injectable code. Take note of its process identifier number.

![malfind output](images/windows.malfind.png)
##
### Q2: What is the child process name of the suspicious process?
**Method:** Using the PID, I can scope in on the exact location using windows.psslist



## Attack Timeline

## MITRE ATT&CK Mapping
| Tactic | Technique | Evidence |
|---|---|---|

## IOCs

## Lessons Learned & Detection Ideas

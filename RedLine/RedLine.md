# RedLine

**Platform: CyberDefenders** | **Type: Memory Forensics** | **Difficulty: Easy** | **Date: 12/13/2024**

## Scenario
- As a member of the Security Blue team, your assignment is to analyze a memory dump using Redline and Volatility tools. Your goal is to trace the steps taken by the attacker on the compromised machine and determine how they managed to bypass the Network Intrusion Detection System (NIDS). Your investigation will identify the specific malware family employed in the attack and its characteristics. Additionally, your task is to identify and mitigate any traces or footprints left by the attacker.

## Tools
- Volatility | Strings | grep

## Walkthrough
### Q1: What is the name of the suspicious process?
**Method:** I always start with `windows.malfind` to find malicious processes that inject code. You can also start with `windows.psscan` and `windows.pslist`, then use `comm` on the outputs.

**Command/Filter:** `Vol -f MemoryDump.mem windows.malfind`

**Finding:** Found `oneetx.exe` with `PAGE_READ_READWRITE` that starts with an `MZ` header, usually an indicator of injectable code. Take note of its process identifier number.

![malfind output](images/windows.malfind.png)
##
### Q2: What is the child process name of the suspicious process?
**Method:** Using the PID, I can search for `onnetx.exe` parent-child anomalies using `windows.pstree` to identify anything interacting with `onnetx.exe`

**Command/Filter:** `Vol -f MemoryDump.mem windows.pstree --pid 5896`

**Finding:** 

![](images/windows.pslist.png)





## Attack Timeline

## MITRE ATT&CK Mapping
| Tactic | Technique | Evidence |
|---|---|---|

## IOCs

## Lessons Learned & Detection Ideas

# RedLine

**Platform: CyberDefenders** | **Type: Memory Forensics** | **Difficulty: Easy** | **Date: 12/13/2024**

## Scenario
- As a member of the Security Blue team, your assignment is to analyze a memory dump using Redline and Volatility tools. Your goal is to trace the steps taken by the attacker on the compromised machine and determine how they managed to bypass the Network Intrusion Detection System (NIDS). Your investigation will identify the specific malware family employed in the attack and its characteristics. Additionally, your task is to identify and mitigate any traces or footprints left by the attacker.

## Tools
- Volatility | Strings | grep

## Walkthrough
### Q1: What is the name of the suspicious process?
**Method:** I always start with `windows.malfind` to find malicious processes that inject code. You can also start with `windows.psscan` and `windows.pslist`, then use `comm` on the outputs.

**Command/Filter:** <pre><code>`vol -f MemoryDump.mem windows.malfind`</code></pre>

**Finding:** Found `oneetx.exe` with `PAGE_EXECUTE_READWRITE` that starts with an `MZ` header. Take note of its process identifier number.

![malfind output](images/windows.malfind.png)

---
### Q2: What is the child process name of the suspicious process?
**Method:** Using the PID from Q1, I can search for `oneetx.exe` parent-child anomalies using `windows.pstree` to identify anything interacting with `onnetx.exe`

**Command/Filter:** <pre><code>`vol -f MemoryDump.mem windows.pstree --pid 5896`</code></pre>

**Finding:** `rundll32.exe`(PID 7732) is spawned by `oneetx.exe`.

![](images/windows.pstree.png)

---
### Q3: What is the memory protection applied to the suspicious process memory region?
**Method:** `windows.malfind` shows memory protection along with malicious programs.

**Command/Filter:** <pre><code>`vol -f MemoryDump.mem windows.malfind`</code></pre>

**Finding:** `PAGE_EXECUTE_READWRITE` 

![](images/windows.malfind.png)

---
### Q4: What is the name of the process responsible for the VPN connection?

**Method:** We have to look at what VPN program is being used, so the first thing to do is check `windows.pslist`, and it helps to check `windows.netscan`

**Command/Filter:** <pre><code>`vol -f MemoryDump.mem windows.pslist | grep "true"`</code></pre>

**Finding:** `Outline.exe` is the VPN being used. It did not show up on `windows.netscan`, but `Tun2socks` did

![](images/windows.pslist.png)

---
### Q5: What is the attacker's IP address? 
**Method:** In Q4, `windows.netscan` shows a foreign IP alongside the date and time of the program used. `Grep` their PIDs

**Command/Filter:** <pre><code>`vol -f MemoryDump.mem windows.netscan`</code></pre>

**Finding:** `77.91.124.20`
![](images/windows.netscan.png)

---
### Q6: What is the full URL of the PHP file that the attacker visited?
**Method:** We have to `memory dump` outputs and use `strings` on outputs; `PID` is very handy for selecting. 

**Command/Filter:** <pre><code>`vol -f MemoryDump.mem windows.memmap --dump --pid 5896` `strings pid 5896.dmp | grep ".php"`</code></pre>

**Finding:** `http://77.91.124.20/store/games/index.php`
![](images/windows.memdump.png)
![](images/strings.pid5896.png)

---
### Q7: What is the full path of the malicious executable?
**Method:** Volatility has a plugin for `filescan`; if you remember, our malicious executable from Q1 is `oneetx.exe` so we need to run `filescan` for `oneetx.exe` to find where it is located in memory. `filescan` usually doesn't show a drive letter, so I used the default C: drive. 

**Command/Filter:** <pre><code>`vol -f MemoryDump.mem windows.filescan | grep "onee"`</code></pre>

**Finding:** `C:\Users\Tammam\AppData\Local\Temp\c3912af058\oneetx.exe` 
![](images/windows.filescan.png)

## MITRE ATT&CK Mapping
| Tactic | Technique | Evidence |
| --- | --- | --- |
| Defense Evasion | [T1218.011 Rundll32](https://attack.mitre.org/techniques/T1218/011/) (suspected) | `windows.pstree` shows `oneetx.exe` (PID 5896) spawned `rundll32.exe` (PID 7732) |
| Command and Control | [T1071.001 Application Layer Protocol: Web Protocols](https://attack.mitre.org/techniques/T1071/001/) | Connection to `77.91.124.20` and a PHP URL (http://77.91.124.20/store/games/index.php) found in process memory with `strings` |
| Command and Control | [T1090 Proxy](https://attack.mitre.org/techniques/T1090/) (Possible) | Outline VPN and `tun2socks` activity seen in `windows.pslist` and `windows.netscan` |
---
### IOCs
- **Attacker IP:** 77.91.124.20
- **Process:** oneetx.exe (PID 5896)
- **Path:** C:\Users\Tammam\AppData\Local\Temp\c3912af058\oneetx.exe
- **URL:** http://77.91.124.20/store/games/index.php 

## Lessons 
- I need to gather more information for MITRE ATT&CK Mappings
- TBD

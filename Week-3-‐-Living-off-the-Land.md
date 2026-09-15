LOLBin Identification and Documentation

1. cmd
- Binary Name and Full Path: cmd.exe C:\Windows\System32\cmd.exe
- Legitimate Function: Provide text-based interface to enter commands.
- How it is abused: Attackers can run identification commands like whoami, ipconfig, net user, etc, as well as running payloads and other scripts.
- MITRE ATT&CK Technique: T1059: Command and Scripting Interpreter/T1059.003 Windows Command Shell
2. nltest
- Binary Name and Full Path: nltest.exe C:\Windows\System32\nltest.exe
- Legitimate Function: Test and troubleshoot active directory channels, and domain controllers in a network.
- How it is abused: Attackers can map out external trust relationships as well as finding the domain controller.
- MITRE ATT&CK Technique: T1482: Domain Trust Discovery
3. netstat
- Binary Name and Full Path: netstat.exe C:\Windows\System32\netstat.exe
- Legitimate Function: Can reveal active TCP connections, listening ports, ethernet stats, IP routing table, IP statistics, etc.
- How it is abused: Can find out what other machines the target is listening and communicating with, and can be used for port scanning.
- MITRE ATT&CK Technique: T1049: System Network Connections Discovery
4. tasklist
- Binary Name and Full Path: tasklist.exe C:\Windows\System32\tasklist.exe
- Legitimate Function: Displays all currently running services and processes.
- How it is abused: Can be used to find actively running defense mechanisms within the computer or its network.
- MITRE ATT&CK Technique: T1057: Process Discovery
5. certutil
- Binary Name and Full Path: certutil.exe C:\Windows\System32\certutil.exe
- Legitimate Function: Used to manage digital certificates, troubleshoot Public Key Infrastructure, and configure Certificate Services.
- How it is abused: Can be used as an alternative to curl to download payloads from remote servers, as well as hide payloads in alternate data streams.
- MITRE ATT&CK Technique: T1140: Deobfuscate/Decode Files or Information/T1105: Ingress Tool Transfer
6. dnscmd 
- Binary Name and Full Path: dnscmd.exe C:\Windows\System32\dnscmd.exe
- Legitimate Function: Command line way to manage Windows DNS Servers
- How it is abused: Attacker can use DnsAdmins access to point DNS to a malicious DLL (Dynamic Link Library) that is hosted on a local or remote SMB share.
- MITRE ATT&CK Technique: T1574.002: Hijack Execution Flow: DLL Side-Loading
7. wmic
- Binary Name and Full Path: wmic.exe C:\Windows\System32\wmic.exe
- Legitimate Function: Provide a terminal for administrators to manage Windows hardware, and processes.
- How it is abused: Attackers can use wmic and its newer version the WMI (Windows Management Instrumentation) to run commands, spy on systems, and move across networks.
- MITRE ATT&CK Technique: T1047
8. makecab
- Binary Name and Full Path: makecab.exe C:\Windows\System32\makecab.exe
- Legitimate Function: Used to compress files into Cabinet (.cab) archives.
- How it is abused: Attackers can use it to write data into ADS as well as possibly using cabinet files to evade detection. Attackers can also more easily pull off data exfiltration this way.
- MITRE ATT&CK Technique: T1560.001: Archive Collected Data: Archive via Utility
9. quser
- Binary Name and Full Path: quser.exe C:\Windows\System32\quser.exe
- Legitimate Function: Can be used to display info about users currently logged into a local machine or a Remote Desktop Session Host server.
- How it is abused: Attackers can see who is logged into the compromised machine and primarily look for high-privilege users, either to abuse or avoid.
- MITRE ATT&CK Technique: T1033: System Owner/User Discovery/ T1087.001: Local Account
10. ldifde
- Binary Name and Full Path: ldifde.exe C:\Windows\System32\ldifde.exe
- Legitimate Function: Used to import/export/modify Active Directory users, groups, or OUs in bulk.
- How it is abused: Attackers can query directory objects, and can be used to export AD data.
- MITRE ATT&CK Technique: T1087: Account Discovery
11. vssadmin
- Binary Name and Full Path: vssadmin.exe C:\Windows\System32\vssadmin.exe
- Legitimate Function: Used for managing the Volume Shadow Copy Service (VSS), which can create, resize, list, and delete shadow copies (point-in-time snapshots of a volume), is used for backups.
- How it is abused: Attackers most notably use it to make a shadow copy of the volume that holds C:\Windows\NTDS\ntds.dit since it is normally locked. Attackers then crack it offline for full domain control.
- MITRE ATT&CK Technique: T1006: Direct Volume Access
12. wevtutil
- Binary Name and Full Path: wevtutil.exe C:\Windows\System32\wevtutil.exe
- Legitimate Function: CMD tool for querying, exporting, and managing event logs, which can include retrieving event data, setting properties, as well as clearing/archiving and more.
- How it is abused: Can be abused to erase evidence of attacker activity, can also be used to search for successful logins.
- MITRE ATT&CK Technique: T1070.001: Indicator Removal: Clear Windows Event Logs/T1654: Log Enumeration

Discovery and Reconnaissance LOLBin Execution

1. quser
- <img width="467" height="53" alt="image" src="https://github.com/user-attachments/assets/5f961eb1-834a-4f99-8467-205bc14568c4" />
- This LOLBin reveals all logged in users on the device. T1033: System Owner/User Discovery/T1087.001: Local Account

2. tasklist
- <img width="387" height="418" alt="image" src="https://github.com/user-attachments/assets/06eb45f1-3e5a-46dc-9aa9-e8cd28796dfa" />
- This LOLBin reveals all running processes on the device. T1057: Process Discovery

3. nltest
- <img width="439" height="38" alt="image" src="https://github.com/user-attachments/assets/3913c5f2-ad79-44ba-871c-47f469c7384b" />
- This LOLBin, with this parameter, is supposed to reveal the domain controllers on the domain. T1482: Domain Trust Discovery

4. wevtutil
- <img width="233" height="220" alt="image" src="https://github.com/user-attachments/assets/8e389610-873a-4f8e-9c6d-eef3f1316a7c" />
- This LOLBIN, with this parameter, reveals all event log names. T1070.001: Indicator Removal: Clear Windows Event Logs/T1654: Log Enumeration

5. netstat
- <img width="352" height="80" alt="image" src="https://github.com/user-attachments/assets/965167a2-b4ab-494c-b740-57a88265f094" />
- This LOLBin reveals active network connections and routing tables. T1049: System Network Connections Discovery

6. ntdsutil
- <img width="307" height="33" alt="image" src="https://github.com/user-attachments/assets/fdbaae34-db21-4538-a71d-f55b33e61723" />
- This LOLBin is supposed to open a prompt within cmd to allow access to various AD menus. T1003.003: OS Credential Dumping: NTDS

7. ping 
- <img width="296" height="149" alt="image" src="https://github.com/user-attachments/assets/9a7d9658-6639-4b9a-857d-abbebf79620c" />
- This LOLBin reveals connection status to attackers. T1018: Remote System Discovery/T1016.001: Internet Connection Discovery/T1016: System Network Configuration Discovery/T1678: Delay Execution/T1095: Non-Application Layer Protocol

8. dnscmd
- <img width="324" height="38" alt="image" src="https://github.com/user-attachments/assets/234cf3c3-1cba-49e1-b44f-596368662708" />
- This LOLBin is "apparently" not installed by default on most workstations, however, allows attackers to manage and troubleshoot DNS servers, as well as connect to fraudulent DLLs. T1574.002: Hijack Execution Flow: DLL Side-Loading

- Which binary revealed the most useful information for lateral movement? 
- Likely either quser or nltest.
- Which binary's output would be most suspicious to a defender? 
- Likely either wevtutil or tasklist.
- Why might a threat actor use wmic.exe instead of PowerShell for system queries?
- The attacker can remain undetected, as there is no script block logging and it evades the Antimalware Scan Interface (AMSI).

Execution, Download, and Defense Evasion LOLBin Execution

1. wmic
- <img width="123" height="23" alt="image" src="https://github.com/user-attachments/assets/9a70c334-108a-422d-94be-4693056e3fc3" />
- Attackers can use wmic to blend in with normal administrative traffic and do commands on the sly.
2. vssadmin
- <img width="528" height="79" alt="image" src="https://github.com/user-attachments/assets/f7c1d65f-82f5-466c-9ca8-e7409f7882d8" />
- Attackers can use vssadmin commands like: "vssadmin delete shadows /all /quiet" to delete copies without generating extra noise or prompting confirmation, which can also allow them to blend in with routine backup deletion.
3. netsh
- <img width="153" height="27" alt="image" src="https://github.com/user-attachments/assets/56b0e370-c14f-4e97-b615-b677de6688ef" />
- Attackers can use netsh to change network routing and hide it inside actual traffic flows using port proxies.
4. taskkill
- <img width="362" height="87" alt="image" src="https://github.com/user-attachments/assets/3ee64e87-79c8-4f29-8613-ec1369d42701" />
- Attackers can shut down detection software if an alert system is not properly set up, and can blend in with management traffic.
5. certutil
- <img width="245" height="27" alt="image" src="https://github.com/user-attachments/assets/5ac98313-be23-4dd7-8cdc-3894225b9b96" />
- Attackers can use flags like "-urlcache" to download files remotely under the disguise of normal operations, as well as can sometimes completely avoid DNS detection.
6. makecab
- <img width="376" height="166" alt="image" src="https://github.com/user-attachments/assets/7f9b5c00-0621-4347-9162-ba67de3033e7" />
- Attackers can bundle sensitive files into a cabinet archive, which could hide file types, and can be named something trusted like inside a McAfee folder. They can also make use of alternate data streams.

- Which LOLBin can download files without triggering typical firewall alerts?
- CertUtil.exe
- How can regsvr32.exe execute code without writing files to disk?
- It does this by downloading and running COM scriptlets through a URL given to the command line.
- Why is msbuild.exe dangerous in environments with .NET installed?
- It can allow attackers to input raw C# code into the Inline Tasks capability, which eventually can automatically execute the code.

 LOLBin Detection and Threat Report

<img width="511" height="251" alt="image" src="https://github.com/user-attachments/assets/7a418c61-fa42-4588-8f08-433e87336d29" />


LOLBins are native commands to the system and are important because they are preinstalled tools and allow attackers to have easily undetectable access to the system depending on the command. LOLBins are used by all kinds of threat actors, but most notibly nation-state actors and ransomware operatives.
<img width="123" height="23" alt="image" src="https://github.com/user-attachments/assets/9a70c334-108a-422d-94be-4693056e3fc3" />
<img width="362" height="87" alt="image" src="https://github.com/user-attachments/assets/3ee64e87-79c8-4f29-8613-ec1369d42701" />
<img width="296" height="149" alt="image" src="https://github.com/user-attachments/assets/9a7d9658-6639-4b9a-857d-abbebf79620c" />

For detection recommendations, it is recommended to set up Parent-Child process monitoring and as well as watching for suspicious flags or syntax usage.

For mitigation recommendations, it is recommended to block unnecessary outbound connections like from certutil.exe or regsvr32.exe, as well as applying least privilege policies, tightening execution control privilege levels, use Endpoint Detection and Response systems, set up detailed logging environments, and more.

- Which LOLBin would be hardest to detect with standard logging?
- Likely wmic/WMI.
- What is the trade-off between blocking LOLBin execution and breaking legitimate system functionality?
- Many of these LOLBins are essential to overall performance for the system, so blocking them would bring operative capabilities to a standstill, so it is necessary for some of these gaps to remain open, you just have to patch it with detection methods.
- How would you prioritize which LOLBins to monitor first?
- I would prioritize near-administrative access LOLBins like wmic, nltest, and any outbound services like ping or certutil the most with fortifications, because they are the most dangerous ones.




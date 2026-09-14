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
- Binary Name and Full Path: dnscmd.exe
- Legitimate Function:
- How it is abused:
- MITRE ATT&CK Technique:
7.
- Binary Name and Full Path:
- Legitimate Function:
- How it is abused:
- MITRE ATT&CK Technique:
8.
- Binary Name and Full Path:
- Legitimate Function:
- How it is abused:
- MITRE ATT&CK Technique:
9.
- Binary Name and Full Path:
- Legitimate Function:
- How it is abused:
- MITRE ATT&CK Technique:
10.
- Binary Name and Full Path:
- Legitimate Function:
- How it is abused:
- MITRE ATT&CK Technique:
11.
- Binary Name and Full Path:
- Legitimate Function:
- How it is abused:
- MITRE ATT&CK Technique:
12.
- Binary Name and Full Path:
- Legitimate Function:
- How it is abused:
- MITRE ATT&CK Technique:
**Task 1: Macro Creation and Delivery**
Submission Requirements:
- [Video](https://github.com/Cdugz/SEC-335-Tech-Journal/blob/main/Macro.mp4)
  - After much troubleshooting, was unable to get the session to start.
- How does the macro achieve code execution?
  - Using event handler keywords, the Macro can be activated and be interpreted by the VBA engine to turn written phrases into commands.
- MITRE ATT%CK ID: T1059.005 (Visual Basic)

**Questions to Answer:**

Why is the "AutoOpen" macro name significant?
- The macro is automatically ran the moment it is opened, since AutoOpen is a native VBA keyword, which makes it ideal for these kinds of attacks, since it doesn't prompt the user.
What defensive measures can organizations implement to block macro-based attacks?
- An organization can disable Macros by default, block Macros from the internet, implement user awareness training, or even require digital signatures or other identification in order to verify the Macro.

**Task 2: Backdoor an Executable**
Submission Requirements:
- [Video](https://github.com/Cdugz/SEC-335-Tech-Journal/blob/main/backdoor.mp4)
- How does this technique achieve persistence and evasion?
  - The -k within the code peforms the payload injection at the same time as the main program, just in a separate instance, letting the oblivious user stay oblivious as they seemly just opened standard putty.
- MITRE ATT%CK ID: T1195.002 (Supply Chain Compromise) and T1036 (Masquerading)

**Questions to Answer:**

Why is it so difficult for antivirus software to detect backdoored executables?
- Certain software only scans for fully malicious files and may not be triggered by the backdoored .exe because the code surrounding the .exe is still legitimate.
How could an attacker distribute a backdoored executable at scale?
- An attacker could use typosquatting, which registers packages with names extremely similar to popular libraries, hoping the wrong version is installed.
What is the risk of using unsigned or unverified software from third-party sources?
- These software could have tampering or lack of integrity, containing malware of other infectious viruses.

**Task 3: Credential-Based Lateral Movement with PSExec**
- Regardless of my days of troubleshooting for this one, I was unable to get this to work.
- Troubleshooting steps:
  - Attempted disabling Win 10 Firewall
  - Enabled "File and Printer Sharing" rules
  - Gained information using smbclient and Get-SmbShareAccess
  - Encountered separate SMB errors:
    - NT_STATUS_LOGON_FAILURE
    - NT_STATUS_ACCESS_DENIED
  - Disabled EnableLUA/UAC
  - Set LocalAccountTokenFilterPolicy = 1
  - Attempted runas commands
    - runas /user:champuser cmd
    - runas /user:.\champuser cmd.
      - resulting in RUNAS ERROR: Unable to acquire user password
  - Investigated Windows event logs, found evidence of attempted access through 7045 and 7040 events
  - Investigated Powershell version information, execution policy and applocker
  - Investigated PSExec module info output
<img width="671" height="196" alt="image" src="https://github.com/user-attachments/assets/8d261965-711c-4212-adec-b5ffb009a916" />
<img width="704" height="157" alt="image" src="https://github.com/user-attachments/assets/8356e063-001d-45d0-8240-3105c06b2c98" />

Questions to Answer:

Why would you use reverse_https instead of reverse_tcp?
- It encrypts your traffic to look like http traffic to avoid firewalls.
Why is using a non-default port important for operational security?
- Doing so can reduce overall traffic noise and clean up log files.
Which of the 9 enumeration commands revealed the most valuable information for lateral movement?
- I would assume either ipconfig or hashdump.
How does the getuid output confirm the stolen credential attack was successful?
- The output confirms that the credentials were valid by the SMB service.

**Task 4: RDP as Initial Access**

Submission Requirements:
- [Video of the RDP connection](https://github.com/Cdugz/SEC-335-Tech-Journal/blob/main/RDPvideo.mp4)
- RDP is used by threat actors to gain interactive GUI control over a victim's system and be able to avoid traditional detection filters.
- MITRE ATT%CK ID: T1021.001 (Remote Services: Remote Desktop Protocol)

Questions to Answer:

How does an RDP session differ from a Meterpreter session in terms of attacker capabilities?
- The RDP session provides an attacker with an interactable gui interface of the victim as opposed to a console based platform.
Why is RDP a preferred method for attackers who want to interact with a graphical environment?
- Presumably because it functions as if it was your own desktop, the interface and all is right there and easily accessible.
What network monitoring indicators would suggest unauthorized RDP access?
- Usually spikes in 3389 TCP traffic, external IP connections, and strangely timed logon events.
How can organizations restrict RDP access to reduce the attack surface?
- Organizations could close port 3389 on external firewalls, and force RDP through VPNs, as well as implement IP whitelisting.


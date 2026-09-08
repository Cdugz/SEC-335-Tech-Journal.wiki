Submission Requisites:

- Screenshot of WinPEAS banner and initial execution
<img width="703" height="451" alt="image" src="https://github.com/user-attachments/assets/eda1d651-5e83-4206-94c0-2a27bd315f7a" />
- Screenshot of the color-coded output summary
<img width="707" height="490" alt="image" src="https://github.com/user-attachments/assets/b942484b-beb7-45af-967b-20604a78655e" />
- Output file saved as winpeas_output_[yourname].txt
<img width="415" height="38" alt="image" src="https://github.com/user-attachments/assets/ed844c7c-219e-41b5-8387-a30b4119605f" />
- Document the command(s) used to run WinPEAS in your Tech Journal
- cd C:\LabTools
- .\winPEASx64.exe
- .\winPEASx64.exe > winpeas_output_camerondugger.txt
- In this instance, I got around Windows Defender flagging my download by creating an excluded folder under the local disk.

What hash algorithm does WinPEAS use for verification? What is the file hash?
- SHA256 
<img width="580" height="57" alt="image" src="https://github.com/user-attachments/assets/06d4eb61-fe46-49dd-827d-f652db7ea476" />
What does the RED/YELLOW/GREEN color coding indicate?
- Red means Privilege findings, Yellow means Links, and Green means protections or configurations.
How long did the full scan take? What factors affect scan duration?
- A few minutes or so. Privilege escalations and misconfigurations can slow that process.

Ten Vulnerabilities:
- Unquoted Service Path: An unquoted service path occurs when a service is installed using a file path that contains spaces and is not in quotes. The other condition that needs to be present is for the path to have write permissions for the current user, where it can then be abused by an attacker. (https://blackpointcyber.com/blog/unlocking-the-mystery-of-unquoted-service-paths-another-opportunity-for-privilege-escalation/)
- How 2 Exploit:
- How 2 Fix:
- AlwaysInstallElevated: A Group Policy that makes the Windows Installer run MSI packages with elevated (SYSTEM) privileges, even when launched by a standard user. Does not restrict which MSI runs elevated. (https://securelayer7.net/learn/privilege-escalation/what-is-alwaysinstallelevated)
- How 2 Exploit:
- How 2 Fix:
- Weak Service Permissions: A low privileged user is allowed to change service configuration - for example change the service binary the service launches when it opens. Allows a low privileged user can overwrite the binary the service launches when it starts. (https://www.ired.team/offensive-security/privilege-escalation/weak-service-permissions)
- Weak Registry Permissions: Adversaries may execute their own malicious payloads by hijacking the Registry entries used by services. Flaws in the permissions for Registry keys related to services can allow adversaries to redirect the originally specified executable to one they control, launching their own code when a service starts. (https://attack.mitre.org/techniques/T1574/011/)
- DLL Hijacking: DLL hijacking is when cyber attackers insert malicious code into an application to infect the way dynamic link libraries load. (https://www.okta.com/identity-101/dll-hijacking/)
- Missing Service Binary: Weak Service Binary Permissions indicate a vulnerability due to insufficient permissions on service executables. This vulnerability can be exploited by an adversary to modify the service executable, granting unauthorized access or potentially elevating system privileges. (https://github.com/nickvourd/Windows-Local-Privilege-Escalation-Cookbook/blob/master/Notes/WeakServiceBinaryPermissions.md)
- Writable PATH Directory: Arises from scenarios where a system admin has modified the system path environment variable to include a directory writable by unprivileged users. (https://www.praetorian.com/blog/red-team-local-privilege-escalation-writable-system-path-privilege-escalation-part-1/)
- Startup Folder Permissions: Occurs when weak ACLs allow unauthorized users to write or modify executable files into Windows Startup directories. (https://attack.mitre.org/techniques/T1547/001/)
- Unattend.xml with Credentials: Checks for Windows unattended installation answer files that may contain plaintext or base64-encoded credentials. These files are used during automated Windows deployments and often left behind after installation, accessible to any user on the system. (https://docs.specterops.io/ghostpack-docs/SharpUp-mdx/checks/unattendedinstallfiles)
- Scheduled Task: Occurs when attackers abuse the Windows Task Scheduler to achieve persistence, privilege escalation, or defense evasion. (https://attack.mitre.org/techniques/T1053/005/)




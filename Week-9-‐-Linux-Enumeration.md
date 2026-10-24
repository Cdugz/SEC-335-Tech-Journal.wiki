## 12 Linux Enumeration Commands:

`id`
- <img width="469" height="65" alt="image" src="https://github.com/user-attachments/assets/db01185a-5b6a-4f41-bba7-8db0ec77d498" />
- `id` reveals to the attacker the current username, UID, group IDs, and lets them see whether the account is privileged or not.
- MITRE ATT&CK ID: T1033/T1069.001



`ps aux`
- <img width="627" height="551" alt="image" src="https://github.com/user-attachments/assets/f5d7d06c-3d42-471d-be35-6a07d986363e" />
- `ps aux` reveals to the attacker the currently running programs, their owners, process IDs, and resource usage details.
- MITRE ATT&CK ID: T1057



`ss -tulnp`
- <img width="617" height="199" alt="image" src="https://github.com/user-attachments/assets/bc9a72d0-7e0d-465c-9ac2-51ed20f964c1" />
- `ss -tulnp` shows the attacker the device's listening ports and network sockets, with process information depending on permissions.
- MITRE ATT&CK ID: T1049



`systemctl list-units --type=service --state=running`
- <img width="628" height="455" alt="image" src="https://github.com/user-attachments/assets/376d36a7-41e0-415b-bf9c-649f25b6c824" />
- `systemctl...` reveals all active system services, which can reveal critical infrastructure such as databases, web servers, or access services like RDP.
- MITRE ATT&CK ID: T1007



`cat /etc/passwd`
- <img width="399" height="450" alt="image" src="https://github.com/user-attachments/assets/f36df32a-6975-4865-971b-4755e15f194e" />
- `cat /etc/passwd` reveals to an attacker the names, IDs, GIDs, home directories, and login shells, of all local user accounts. (Can also use `less` instead of `cat` for a more tangible list.)
- MITRE ATT&CK ID: T1087.001



`cat /etc/group`
- <img width="389" height="531" alt="image" src="https://github.com/user-attachments/assets/e19463ab-d8f7-431e-a00a-08dd138fcc8f" />
- `cat /etc/group` lets the attacker see local group names, IDs, and additional group members. (Can also use `less` instead of `cat` for a more tangible list.)
- MITRE ATT&CK ID: T1069.001



`getent group sudo`
- <img width="365" height="67" alt="image" src="https://github.com/user-attachments/assets/08003aa3-0419-48b5-9f58-06687ba54cdb" />
- `getent group sudo` reveals all members specifically listed within the sudo group to the attacker.
-  MITRE ATT&CK ID: T1069.001



`ip addr`
- <img width="628" height="361" alt="image" src="https://github.com/user-attachments/assets/48b87951-76ed-4c1e-8893-56018b263005" />
- `ip addr`/`ip addr show` reveals network interfaces, interface status, subnet info, and IP addresses to an attacker.
- MITRE ATT&CK ID: T1016



`sudo ufw status`
- <img width="253" height="59" alt="image" src="https://github.com/user-attachments/assets/c0fee7ca-5e87-4287-a94c-1b4e894627f2" />
- `sudo ufw status` reveals the status of the UFW firewall, its default policies, and configurations. (depends on the system as well, since `firewall-cmd --list-all` can also be valid.)
- MITRE ATT&CK ID: T1518.001



`ip neigh`
- <img width="469" height="58" alt="image" src="https://github.com/user-attachments/assets/c7b363f0-1000-45e1-8a71-2fb1a1c3c4f6" />
- `ip neigh`/`ip neigh show` reveals the ARP table of the device, showing info such as the interface, MAC Address, and the overall state.
- MITRE ATT&CK ID: T1018



`df -t cifs`
- <img width="263" height="59" alt="image" src="https://github.com/user-attachments/assets/a0b9cfee-5ee3-4058-854b-37b8b60c55ad" />
- `df -t cifs` reveals any active SMB shares within the system.
- MITRE ATT&CK ID: T1049



`uname -a`
- <img width="628" height="69" alt="image" src="https://github.com/user-attachments/assets/ace20820-2eee-4a60-a383-511f151ab1c9" />
- `uname -a` reveals the generic system information for the device, including the hostname, kernel name, kernel version/release, and any hardware topology.

## 20 More Enumeration Commands:

`sudo -l`
- <img width="627" height="183" alt="image" src="https://github.com/user-attachments/assets/3b7aedc6-0636-478f-ab98-1987839320c4" />
- `sudo -l` reveals the commands the current user is permitted to run through sudo, which includes those that may not need a password.
- MITRE ATT&CK ID: T1548.003



`w; last -a`
- <img width="621" height="196" alt="image" src="https://github.com/user-attachments/assets/54d89c09-cd07-43cb-82c5-283da8c28403" />
- `w; last -a` reveals current users, login times, originating terminals or hosts, recorded logins, and session activity.
- MITRE ATT&CK ID: T1033



`cat /home/*/.bash_history` or `history`
- <img width="600" height="545" alt="image" src="https://github.com/user-attachments/assets/53b9eb27-5a76-493f-af1b-a8c0716e774b" />
- `cat...` reveals the bash history of a user, which can expose infrastructure topology or specific paths.
- MITRE ATT&CK ID: T1552.003



`printenv; ps eww -u "$(id -un)"`
- <img width="634" height="582" alt="image" src="https://github.com/user-attachments/assets/61ee2720-c6e5-4159-b8eb-02ce38d1ef55" />
- `printenv...` reveals the shell configuration application settings, and executable search paths among others.
- MITRE ATT&CK ID: T1574.007



`find / -type f -perm /6000 -print 2>/dev/null`
- <img width="600" height="580" alt="image" src="https://github.com/user-attachments/assets/0eb66726-6847-47f4-ac8d-94ce21c11157" />
- `find / -type f...` can reveal executables with SUID or SGID permissions, which can run with/without the owner's privileges.
- MITRE ATT&CK ID: T1548.001



`getcap -r / 2>/dev/null`
- <img width="630" height="267" alt="image" src="https://github.com/user-attachments/assets/f4c838d4-2dda-41ec-b058-a051b9589dbb" />
- `getcap...` can reveal linux files that grant specific permissions without acquiring root.
- MITRE ATT&CK ID: T1548.001



`systemctl list-timers --all; ls -la /etc/cron.d /etc/cron.daily /etc/cron.hourly /etc/cron.weekly /etc/cron.monthly`
- <img width="636" height="355" alt="image" src="https://github.com/user-attachments/assets/7c7b5a0a-cb6a-42e6-b644-39a848f37f4e" />
- `systemctl list-timers...` reveals systemd timers and cron configuration locations, which can reveal reoccurring jobs.
- MITRE ATT&CK ID: T1053.003/T1053.006



`systemctl --type=service --all --no-pager`
- <img width="642" height="499" alt="image" src="https://github.com/user-attachments/assets/1585bce6-17c5-4dfe-b57f-b9a2058eedd0" />
- `systemctl --type=service...` can reveal service names and service states that can expose antivirus, EDR, IDS, or types of endpoint monitoring.
- MITRE ATT&CK ID: T1518.001



`apt list --installed`
- <img width="626" height="581" alt="image" src="https://github.com/user-attachments/assets/80035f1f-ba8f-4282-9744-13a344b24dba" />
- `apt list --installed` can expose all installed services on the device.
- MITRE ATT&CK ID: T1518



`cat /proc/version`
- <img width="633" height="99" alt="image" src="https://github.com/user-attachments/assets/5be258a4-a2a9-4d4c-8b4e-b99a15d1f0e5" />
- `cat /proc/version` can reveal the kernel release, compiler, and build info, which may help an attacker determine compatibility.
- MITRE ATT&CK ID: T1082



`findmnt; df -hT`
- <img width="628" height="435" alt="image" src="https://github.com/user-attachments/assets/d9723f35-f77a-40a6-86e5-a0ecf8577932" />
- `findmnt; df -hT` enables an attacker to see mount points, filesystem types, disk space, and storage usage.
- MITRE ATT&CK ID: T1082



`ls -la ~/.ssh`, `cat ~/.ssh/authorized_keys`, `cat /etc/ssh/ssh_config`
- <img width="595" height="581" alt="image" src="https://github.com/user-attachments/assets/f992e7a2-ca5a-4eb1-92ab-4cbf2d3177b1" />
- These commands can reveal SSH private key locations, authorized key files, and the local SSH config settings.
- MITRE ATT&CK ID: T1552.004/T1098.004



`ls -la /etc/shadow`
- <img width="457" height="62" alt="image" src="https://github.com/user-attachments/assets/177b250f-e976-4474-b717-1c431762f185" />
- `ls -la /etc/shadow` can reveal file ownership, permissions, and determine whether the current user can read /etc/shadow.
- MITRE ATT&CK ID: T1003.008



`sudo journalctl -t systemd-logind -t ssh`
- <img width="625" height="143" alt="image" src="https://github.com/user-attachments/assets/1cbc2259-64e2-4ee3-a772-f8c9e9f848ed" />
- `sudo journalctl...` can reveal any recorded failed logins and SSH authentications, which can reveal usernames, and source IPs.
- MITRE ATT&CK ID: T1654



`docker ps` and `ls -la /var/run/docker.sock /run/containerd/containerd.sock /run/crio/crio.sock`
- <img width="574" height="54" alt="image" src="https://github.com/user-attachments/assets/a6a24002-57ec-4b2f-ad01-5f48af9386b6" />
- These commands can reveal any running containers and their container runtime socket permissions.
- MITRE ATT&CK ID: T1613/T1611



`sestatus` and `sudo aa-status`
- <img width="395" height="566" alt="image" src="https://github.com/user-attachments/assets/86e7d7a2-cf08-477c-be8e-afada1ae7ca8" />
- These commands can reveal whether or not SELinux is running, and the overall status of AppArmor profiles which can let an attacker know how to move forward.
- MITRE ATT&CK ID: T1518.001



`exportfs -v`
- <img width="628" height="82" alt="image" src="https://github.com/user-attachments/assets/44c91b89-b5d9-4c55-a1e6-c7902fb01205" />
- `exportfs -v` can reveal a detailed list of currently active exports + their options.
- MITRE ATT&CK ID: T1135



`hostname/hostnamectl`, `hostname -f`, `realm list`
- <img width="417" height="229" alt="image" src="https://github.com/user-attachments/assets/a6e77357-f944-478d-abb6-6ad1ffecdd75" />
- Reveals host identity, FQDN info, and domain/realm information.
- MITRE ATT&CK ID: T1016



`find / -xdev -type f -perm -002 2>/dev/null`
- <img width="491" height="66" alt="image" src="https://github.com/user-attachments/assets/a0eef831-be4d-45c4-9bf1-da56ad1d2ca1" />
- Reveals any world-writable files/directories within the system.
- MITRE ATT&CK ID: T1083



`sudo lsof -nP`/`sudo lsof +L1`
- <img width="625" height="495" alt="image" src="https://github.com/user-attachments/assets/16381b73-0135-47a5-a1c6-2a9c26e25827" />
- Reveals any files opened by running processes, including recently deleted ones that are still open.
- MITRE ATT&CK ID: T1007

## 5 Additional Enumeration Commands:

`cat /etc/resolv.conf`
- <img width="629" height="467" alt="image" src="https://github.com/user-attachments/assets/c551047c-56b5-4544-8b83-48ee7e4262c9" />
- `cat /etc/resolv.conf` reveals to an attacker the configured DNS servers and resolver search domains.
- MITRE ATT&CK ID: T1016



`cat /proc/net/route`
- <img width="633" height="308" alt="image" src="https://github.com/user-attachments/assets/e783021f-2350-43cd-98e6-1218dcf93cce" />
- `cat /proc/net/route` can reveal to an attacker the network interfaces, destination networks, routing info, and gateways of the network.
- MITRE ATT&CK ID: T1016



`uptime`
- <img width="585" height="53" alt="image" src="https://github.com/user-attachments/assets/eca60279-4aa5-4110-9fe9-36df94990ed4" />
- `uptime` reveals how long the system has been running, including logged-in user count, which can help an attacker figure out activity patterns.
- MITRE ATT&CK ID: T1082



`cat /proc/modules`
- <img width="576" height="502" alt="image" src="https://github.com/user-attachments/assets/5db6df81-30db-40a8-aaa5-11c8ebe0580e" />
- `cat /proc/modules` reveals loaded kernel modules, their memory sizes, dependencies, and usage counts, which can reveal hardware drivers, virtualization modules, and various security modules.
- MITRE ATT&CK ID: T1082



`ulimit -a`
- <img width="507" height="310" alt="image" src="https://github.com/user-attachments/assets/af433e75-c223-41c9-ada7-87d0861b2893" />
- `ulimit -a` can show an attacker any limits to process counts, memory, open files, and CPU time, among others. Allows an attacker to determine the constraints of the system.
- MITRE ATT&CK ID: T1082

## Script for Forwarding Outputs to output.txt:
- <img width="628" height="546" alt="image" src="https://github.com/user-attachments/assets/c123f633-e3b4-4620-819c-5dcebac85b93" />

## Compressing output.txt:

**tar:**
- `tar -czvf output.tar.gz output.txt`
- (This uses tar and gzip together since tar only packages the file, instead of compressing it.)
- <img width="432" height="63" alt="image" src="https://github.com/user-attachments/assets/86603060-de77-4eb9-bc6e-d327cf992bf2" />


**gzip:**
- `gzip -k output.txt`
- <img width="466" height="69" alt="image" src="https://github.com/user-attachments/assets/202b9cbe-579d-4dd2-a0ea-48bc9e0cca34" />


**zip:**
- `zip output.zip output.txt`
- <img width="569" height="86" alt="image" src="https://github.com/user-attachments/assets/d687599d-57fa-418b-bd76-fea9dd29c4b7" />

**7z:**
- `7z a output.7z output.txt`
- <img width="627" height="339" alt="image" src="https://github.com/user-attachments/assets/6488e864-67f5-4ee7-a22d-4fb048b42004" />
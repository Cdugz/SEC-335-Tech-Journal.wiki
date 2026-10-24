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
- (ss)
- `sudo -l` reveals the commands the current user is permitted to run through sudo, which includes those that may not need a password.
- MITRE ATT&CK ID: T1548.003



`w; last -a`
- (ss)
- `w; last -a` reveals current users, login times, originating terminals or hosts, recorded logins, and session activity.
- MITRE ATT&CK ID: T1033



`cat /home/*/.bash_history`
- (ss)
- `cat...` reveals the bash history of a user, which can expose infrastructure topology or specific paths.
- MITRE ATT&CK ID: T1552.003



`printenv; ps eww -u "$(id -un)"`
- (ss)
- `printenv...` reveals the shell configuration application settings, and executable search paths among others.
- MITRE ATT&CK ID: T1574.007



`find / -type f -perm /6000 -print #2>/dev/null`
- (ss)
- `find / -type f...` can reveal executables with SUID or SGID permissions, which can run with/without the owner's privileges.
- MITRE ATT&CK ID: T1548.001



`getcap -r / #2>/dev/null`
- (ss)
- `getcap...` can reveal linux files that grant specific permissions without acquiring root.
- MITRE ATT&CK ID: T1548.001



`systemctl list-timers --all; ls -la /etc/cron.d /etc/cron.daily /etc/cron.hourly /etc/cron.weekly /etc/cron.monthly`
- (ss)
- `systemctl list-timers...` reveals systemd timers and cron configuration locations, which can reveal reoccurring jobs.
- MITRE ATT&CK ID: T1053.003/T1053.006



`systemctl --type=service --all --no-pager`
- (ss)
- `systemctl --type=service...` can reveal service names and service states that can expose antivirus, EDR, IDS, or types of endpoint monitoring.
- MITRE ATT&CK ID: T1518.001



`apt list --installed`
- (ss)
- `apt list --installed` can expose all installed services on the device.
- MITRE ATT&CK ID: T1518



`cat /proc/version`
- (ss)
- `cat /proc/version` can reveal the kernel release, compiler, and build info, which may help an attacker determine compatibility.
- MITRE ATT&CK ID: T1082



`findmnt; df -hT`
- (ss)
- `findmnt; df -hT` enables an attacker to see mount points, filesystem types, disk space, and storage usage.
- MITRE ATT&CK ID: T1082



`ls -la ~/.ssh`, `cat ~/.ssh/authorized.keys`, `cat /etc/ssh/ssh_config`
- (ss)
- These commands can reveal SSH private key locations, authorized key files, and the local SSH config settings.
- MITRE ATT&CK ID: T1552.004/T1098.004



`ls -la /etc/shadow`
- (ss)
- `ls -la /etc/shadow` can reveal file ownership, permissions, and determine whether the current user can read /etc/shadow.
- MITRE ATT&CK ID: T1003.008



`sudo journalctl -t systemd-logind -t ssh`
- (ss)
- `sudo journalctl...` can reveal any recorded failed logins and SSH authentications, which can reveal usernames, and source IPs.
- MITRE ATT&CK ID: T1654



`docker ps` and `ls -la /var/run/docker.sock /run/containerd/containerd.sock /run/crio/crio.sock`
- (ss)
- These commands can reveal any running containers and their container runtime socket permissions.
- MITRE ATT&CK ID: T1613/T1611



`sestatus` and `sudo aa-status`
- (ss)
- These commands can reveal whether or not SELinux is running, and the overall status of AppArmor profiles which can let an attacker know how to move forward.
- MITRE ATT&CK ID: T1518.001



`exportfs -v`
- (ss)
- `exportfs -v` can reveal a detailed list of currently active exports + their options.
- MITRE ATT&CK ID: T1135



`hostname/hostnamectl`, `hostname -f`, `realm list`
- (ss)
- Reveals host identity, FQDN info, and domain/realm information.
- MITRE ATT&CK ID: T1016



`find / -xdev -type f -perm -002 #2>/dev/null`
- (ss)
- Reveals any world-writable files/directories within the system.
- MITRE ATT&CK ID: T1083



`sudo lsof -nP`/`sudo lsof +L1`
- (ss)
- Reveals any files opened by running processes, including recently deleted ones that are still open.
- MITRE ATT&CK ID: T1007

## 5 Additional Enumeration Commands:

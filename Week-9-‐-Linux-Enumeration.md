## 12 Linux Enumeration Commands:

`id`
- (screenshot)
- `id` reveals to the attacker the current username, UID, group IDs, and lets them see whether the account is privileged or not.
- MITRE ATT&CK ID: T1033/T1069.001

`ps aux`
- (screenshot)
- `ps aux` reveals to the attacker the currently running programs, their owners, process IDs, and resource usage details.
- MITRE ATT&CK ID: T1057

`ss -tulnp`
- (screenshot)
- `ss -tulnp` shows the attacker the device's listening ports and network sockets, with process information depending on permissions.
- MITRE ATT&CK ID: T1049

`systemctl list-units --type=service --state=running`
- (screenshot)
- `systemctl...` reveals all active system services, which can reveal critical infrastructure such as databases, web servers, or access services like RDP.
- MITRE ATT&CK ID: T1007

`cat /etc/passwd`
- (screenshot)
- `cat /etc/passwd` reveals to an attacker the names, IDs, GIDs, home directories, and login shells, of all local user accounts. (Can also use `less` instead of `cat` for a more tangible list.)
- MITRE ATT&CK ID: T1087.001

`cat /etc/group`
- (screenshot)
- `cat /etc/group` lets the attacker see local group names, IDs, and additional group members. (Can also use `less` instead of `cat` for a more tangible list.)
- MITRE ATT&CK ID: T1069.001

`getent group sudo`
- (screenshot)
- `getent group sudo` reveals all members specifically listed within the sudo group to the attacker.
-  MITRE ATT&CK ID: T1069.001

`ip addr`
- (screenshot)
- `ip addr`/`ip addr show` reveals network interfaces, interface status, subnet info, and IP addresses to an attacker.
- MITRE ATT&CK ID: T1016

`sudo ufw status`
- (screenshot)
- `sudo ufw status` reveals the status of the UFW firewall, its default policies, and configurations. (depends on the system as well, since `firewall-cmd --list-all` can also be valid.)
- MITRE ATT&CK ID: T1518.001

`ip neigh`
- (screenshot)
- `ip neigh`/`ip neigh show` reveals the ARP table of the device, showing info such as the interface, MAC Address, and the overall state.
- MITRE ATT&CK ID: T1018

`df -t cifs`
- (screenshot)
- `df -t cifs` reveals any active SMB shares within the system.
- MITRE ATT&CK ID: T1049

`uname -a`
- (screenshot)
- `uname -a` reveals the generic system information for the device, including the hostname, kernel name, kernel version/release, and any hardware topology.
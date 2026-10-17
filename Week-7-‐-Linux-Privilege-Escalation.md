## PHASE 1: V1 - Writable Directory + Root Cron (Script Hijacking)
**The purpose of this exercise was to overwrite a root-run script with a single-shot payload in order to gain root privileges.**

**DELIVERABLES:**
Obtain root access and prove it using `id`, and show output of `ss -plunt`. Hostname must be included in the screenshot. 
- Screenshot:
- <img width="633" height="416" alt="Screenshot 2026-10-15 203610" src="https://github.com/user-attachments/assets/d7a707ac-d6f6-4a58-b0bd-c23e7b27a2ad" />

**ENTIRE WORKFLOW:**
- <img width="636" height="194" alt="Screenshot 2026-10-15 202539" src="https://github.com/user-attachments/assets/fdc0a338-c3cf-4eb9-a31b-96655fdcb1c4" />
- <img width="633" height="416" alt="Screenshot 2026-10-15 203610" src="https://github.com/user-attachments/assets/72a945a9-1534-4e99-881c-057368248a7f" />

## PHASE 2: V2 - sudo NOPASSWD Wildcard Command (find)
**The purpose of this exercise is to learn why a wildcard in a sudoers command defeats the restriction, and to turn `find -exec` into a root shell initiator.**

**DELIVERABLES:**
Obtain root access and prove it using `id`, showing the output of `find`. Hostname must be included in the screenshot.
- Screenshot:
- <img width="543" height="119" alt="image" src="https://github.com/user-attachments/assets/d19124bf-e315-45d3-9249-c022ebe7a31e" />

**ENTIRE WORKFLOW:**
- <img width="620" height="294" alt="image" src="https://github.com/user-attachments/assets/1229e9ca-65c4-4050-a046-0963c053fd3a" />

## PHASE 3: V3 - World-Writable Root Cron Script
**The purpose of this exercise is to learn why the contents of a root-run file are more important than its path, and that it can be overwritten.

**DELIVERABLES:**
Obtain root access and prove it using `id`, show the script created under `/opt/lab/scripts/rotate.sh`, and include the output of `/tmp/rootshell -p`. Include hostname.
- Screenshot:
- <img width="623" height="229" alt="image" src="https://github.com/user-attachments/assets/deba3972-1b94-4a0f-a894-04403dfb8391" />

**ENTIRE WORKFLOW:**
- <img width="622" height="353" alt="image" src="https://github.com/user-attachments/assets/640d8958-e6f9-4a76-a418-4e741e88c4dc" />

## PHASE 4: V4 - Missing Binary on a Writable Path
**The purpose of this exercise is to plant a missing binary by exploiting a file within a directory that shouldn't exist.**

**DELIVERABLES:**
Obtain root access and prove it using `id`, show the output of the agent script and `/tmp/rootshell -p`, include hostname.
- Screenshot:
- <img width="622" height="167" alt="image" src="https://github.com/user-attachments/assets/37803355-c157-4d91-aba0-81c38df9b59f" />

**ENTIRE WORKFLOW:**
- <img width="621" height="352" alt="image" src="https://github.com/user-attachments/assets/60b63dff-4b23-4147-be17-b36e2c32db50" />

## PHASE 5: V5 - Root PATH Hijack (profile.d)
**The purpose of this exercise is to plant a command that a root login shell with run with basic privileges.**

**DELIVERABLES:**
Obtain root access and prove it using `id`, show the output of the `/etc/profile.d/` script, and `/tmp/rootshell -p`. Include hostname.
- Screenshot:
- <img width="621" height="251" alt="image" src="https://github.com/user-attachments/assets/49ba2076-44f3-409f-bda4-041215cc004e" />

**ENTIRE WORKFLOW:**
- <img width="616" height="380" alt="image" src="https://github.com/user-attachments/assets/8f582430-d4c4-46f4-b7e3-baa58c97851f" />

## PHASE 6: V6 - World-Writable MOTD Directory
**The purpose of this exercise is to plant a script within `/etc/update-motd.d/` and trigger it by relogging through ssh.**

**DELIVERABLES:**
Obtain root access and prove it using `id`, show the output of the `/etc/updated-motd.d/` script, and of `/tmp/rootshell -p`. Include hostname.
- Screenshots:
- <img width="480" height="84" alt="image" src="https://github.com/user-attachments/assets/7371b860-cf4e-4d91-a8ac-76e54f00db96" />
- <img width="622" height="88" alt="image" src="https://github.com/user-attachments/assets/6e9a2095-73eb-4461-bb85-9e9a0854d28f" />

**ENTIRE WORKFLOW:**
- <img width="621" height="546" alt="image" src="https://github.com/user-attachments/assets/364c2979-ad97-4f49-9e70-0963d502d49e" />
- <img width="617" height="185" alt="image" src="https://github.com/user-attachments/assets/0884728b-c098-4c7a-a5b0-3ca0eaf7b446" />

## PHASE 7: V7 - SUID Python Binary
**THe purpose of this exercise is to escalate privilege level through a python one-liner, and to spot SUID binaries outside the standard path.**

**DELIVERABLES:**
Obtain root access and prove it by using `id`, show the python one-liner and the hostname.
- Screenshot:
- <img width="621" height="125" alt="image" src="https://github.com/user-attachments/assets/802e56fe-5375-4425-98ae-a9d48b595967" />

**ENTIRE WORKFLOW:**
- <img width="622" height="592" alt="image" src="https://github.com/user-attachments/assets/38e65bc4-7e32-4ae8-8291-e94bade66136" />
- <img width="623" height="90" alt="image" src="https://github.com/user-attachments/assets/a33db49f-4f07-4cc8-9876-95950ca40d2b" />









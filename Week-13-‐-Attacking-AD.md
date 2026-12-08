## 1: Rules and Lab Access

**Using `nc` to probe for available attack vectors:**
- Screenshot:
- <img width="477" height="350" alt="image" src="https://github.com/user-attachments/assets/ed22e55b-40c4-4665-93b0-c217385ad6a1" />


## 2: Kerberos in Five Minutes

Hand Drawn Diagram:
- <img width="885" height="683" alt="Untitled" src="https://github.com/user-attachments/assets/17a07c05-55bd-4d59-a24d-a89f93ab8c03" />

**Why can any domain user kerberoast any SPN account?**
- This is because Kerberos allows any valid user to get a ticket, and it will be encrypted no matter if the user was authenticated/validated or not.

Attack Map:
- <img width="586" height="650" alt="image" src="https://github.com/user-attachments/assets/ba7cee84-deb7-4ae0-bcc8-aed83b7c5165" />

## 3: Initial Access

**Unleashing a /x64/meterpreter/reverse_tcp on Docker:**
- Screenshot:
- <img width="617" height="379" alt="image" src="https://github.com/user-attachments/assets/a2d1c318-1bba-4815-ac31-9b52eb56e63e" />

## 4: Kerberoasting

**Using Rubeus.exe to initiate a kerberoast: (preloaded onto C:\Tools\)**
- `C:\Tools\rubeus.exe kerberoast /domain:ws08.local /dc:192.168.77.53 /creduser:ws08.local\student01 /credpassword:ChamplainWaze! /format:hashcat /outfile:hashes.txt /nowrap`

`svc_sql$ws08.local$MSSQLSvc` --> Account name **$** realm **$** SPN

- First Hash with Account Name and SPN highlighted:
- <img width="727" height="311" alt="image" src="https://github.com/user-attachments/assets/30a784e8-b4ba-4278-abe2-a2b0b50c6782" />
- Second Hash with Account Name and SPN highlighted:
- <img width="729" height="284" alt="image" src="https://github.com/user-attachments/assets/e4aa22df-7f12-4a2f-ac57-57559a85eddc" />
- Third Hash with Account Name and SPN highlighted:
- <img width="728" height="268" alt="image" src="https://github.com/user-attachments/assets/dcfe501d-ad3f-4d80-bedd-5c1044d6832c" />

## 5: Cracking

I was unable to figure out a way to transfer the files over to the Kali VM from the target VM. I attempted:
- SMBSharing
- Curl
- Python Hosting
- meterpreter download
- netcat
- scp
- wget

## 6: Golden Ticket

## 7: Post-Exploitation

## 8: Detection Write-Up

## 9:

## 10:

## 11:


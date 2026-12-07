## PHASE 1: Rules and Lab Access

**Using `nc` to probe for available attack vectors:**
- Screenshot:
- <img width="477" height="350" alt="image" src="https://github.com/user-attachments/assets/ed22e55b-40c4-4665-93b0-c217385ad6a1" />


## PHASE 2: Kerberos in Five Minutes

Hand Drawn Diagram:
- <img width="885" height="683" alt="Untitled" src="https://github.com/user-attachments/assets/17a07c05-55bd-4d59-a24d-a89f93ab8c03" />

**Why can any domain user kerberoast any SPN account?**
- This is because Kerberos allows any valid user to get a ticket, and it will be encrypted no matter if the user was authenticated/validated or not.

Attack Map:
- <img width="586" height="650" alt="image" src="https://github.com/user-attachments/assets/ba7cee84-deb7-4ae0-bcc8-aed83b7c5165" />

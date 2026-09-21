**TASK 1: ENUMERATION**

12 LOLBINs and their output files:

- whoami /all
  - output: 
<img width="719" height="496" alt="image" src="https://github.com/user-attachments/assets/7bce1222-68bb-4e5a-b96f-f7c725611844" />




- tasklist
  - output: 
<img width="531" height="349" alt="image" src="https://github.com/user-attachments/assets/2c22c839-cb31-4062-bd2f-163df74991b7" />




- netstat
  - output: 
<img width="532" height="348" alt="image" src="https://github.com/user-attachments/assets/fb00fdbc-acdc-4014-a820-5d7aa5b46a89" />
 



- sc query
  - output: 
<img width="529" height="348" alt="image" src="https://github.com/user-attachments/assets/6ec71047-33d6-4ba5-9fb4-4224b48a53a2" />




- net user
  - output: 
<img width="529" height="348" alt="image" src="https://github.com/user-attachments/assets/9dac057c-7fb7-4bc5-8678-6d7130c8ef3c" />




- net localgroup
  - output: 
<img width="529" height="350" alt="image" src="https://github.com/user-attachments/assets/d2e0dda8-fe67-4ad8-ba03-beb7108a237e" />




- net localgroup administrators
  - output: 
<img width="530" height="350" alt="image" src="https://github.com/user-attachments/assets/1c315cd3-c32b-473c-a3e9-24f95228bb64" />




- netsh/ipconfig
  - output: 
<img width="531" height="348" alt="image" src="https://github.com/user-attachments/assets/887f61cd-1ca1-4cfe-ac9e-f77750d5696d" /> 
<img width="528" height="349" alt="image" src="https://github.com/user-attachments/assets/73e14fb6-b482-43b9-abda-a1bb40d3c08f" />
- (No output for netsh because it opens a configuration terminal.)




- netsh advfirewall show allprofiles
  - output: 
<img width="529" height="348" alt="image" src="https://github.com/user-attachments/assets/27ad7d79-e43b-4ad8-8595-2bd4975f47f8" />




- arp -a
  - output: 
<img width="528" height="348" alt="image" src="https://github.com/user-attachments/assets/78b87695-f2ea-4e7d-9ce3-7f7eee6253e8" />




- net session
  - output: 
<img width="531" height="347" alt="image" src="https://github.com/user-attachments/assets/2bcf23ce-f819-4c06-89d7-5a9963a779dd" />




- systeminfo
  - output: 
<img width="530" height="348" alt="image" src="https://github.com/user-attachments/assets/f5470685-56ad-436c-b2c9-cbacaf08e7af" />


**COMMAND USED FOR REDIRECTING:**
- LOLBIN > C:\Users\champuser\temp\*.txt

**COMMAND USED FOR COMPACTING THE FILES:**
- & "C:\Program Files\7-Zip\7z.exe" a archive.zip C:\Users\champuser\temp

**ADDITIONAL RESEARCH - 5 LOLBINS:**
- Diskshadow.exe
- Uses/flags:
  - diskshadow.exe /s file.txt
  - diskshadow> exec file.exe
- Diskshadow is a tool that exposes the core functionality of the Volume Shadow Copy Service (VSS).
  - Attackers may use it to execute commands from a prepared diskshadow script in order to exfiltrate data from VSS, or execute commands using diskshadow in order to spawn child processes, being able to bypass defensive counter measures.



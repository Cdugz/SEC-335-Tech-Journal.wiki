**Task 1: Macro Creation and Delivery**


**Task 2: Backdoor an Executable**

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


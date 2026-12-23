# Windows-Active-Directory-Group-Policy-Object-Lab

A hands-on home lab demonstrating Active Directory Domain Services (AD DS), Organizational Unit (OU) structuring, and Group Policy Object (GPO) hardening in a virtualized VMware Workstation environment.

## Lab Topology
* **Domain:** `RTS-SERVER.LOCAL`
* **Domain Controller (`RTS-DC1`):** Windows Server 2025 (`192.168.4.9`) — AD DS, Integrated DNS, GPMC
* **Client (`ROHITW11VM`):** Windows 11 Pro (`192.168.4.10`, DNS pointed to `192.168.4.9`)

## What Was Configured
1. **AD DS & DNS:** Configured static IPv4 addressing, promoted `RTS-DC1` to a Domain Controller, and verified forest/domain health via `Get-ADDomain`.
2. **OU Hierarchy & Domain Join:** Created `CorpUsers`, `CorpWorkstations`, `IT_Admins`, and `HR` OUs; domain-joined `ROHITW11VM` and verified authentication with `whoami /fqdn`.
3. **5 Group Policy Objects (GPOs):**
   * `GPO_Password_Policy`: Complexity enabled, 8-char min length, 90-day max age, 3-attempt lockout.
   * `GPO_Block_USB_Storage`: Blocked read, write, and execute on removable disks and WPD devices.
   * `GPO_Logon_Banner_Drive`: Mapped `S:` drive to `\\RTS-DC1\Sales-Data` with role-based NTFS permissions.
   * `GPO_Windows_Firewall`: Enabled Domain profile firewall, hid notifications, allowed inbound ICMP echo.
   * `GPO_Folder_Redirection`: Redirected HR user folders to a centralized server location.
4. **Verification:** Confirmed policy application and enforcement on `ROHITW11VM` using `gpupdate /force`, `gpresult /r`, Registry Editor checks, and live access-denied tests for USB storage and restricted NTFS shares.

## Documentation
See `Project_01_AD_GPO_Lab_Template_2.docx` in this repository for the full step-by-step POC and verification screenshots.

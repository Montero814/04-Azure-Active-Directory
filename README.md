# 04-Azure-Active-Directory# Microsoft Azure: Active Directory within Azure VMs

**Author:** Arlette Montero

## Project summary

This project documents a Windows domain lab hosted in Azure. FZ-DC01 runs Windows Server 2022 and hosts the `fitzone.local` domain and DNS. The lab includes organizational units, an `it.test` account, an IT Support security group, DNS configuration, domain-join steps and SMB shared-folder access verification. The README distinguishes screenshot-backed steps from standard reproduction instructions.

## Environment

- Microsoft Azure / FitZone Gym simulated lab
- Domain: `fitzone.local` (where applicable)
- Tools: PowerShell, Windows administration and relevant application tools

## Screenshot evidence

### A1 — A1 azure deployment complete fz dc01

<img width="831" height="481" alt="A1-azure-deployment-complete-fz-dc01" src="https://github.com/user-attachments/assets/b008bfc8-ee2b-4ebd-a4b9-75eb66aef6f6" />

### A4 — A4 active directory domain info

<img width="1362" height="774" alt="A4-active-directory-domain-info" src="https://github.com/user-attachments/assets/ca941be6-5d20-465a-801d-69d4fc51caec" />

### A5 — A5 organizational unit creation

<img width="961" height="330" alt="A5-organizational-unit-creation_1" src="https://github.com/user-attachments/assets/a449363c-f802-4052-a133-0f19f619c1e1" />

### A6 — A6 dns configuration and domain join

<img width="1233" height="974" alt="A6-dns-configuration-and-domain-join" src="https://github.com/user-attachments/assets/6f3703b0-72db-4611-b318-54aeabe6b87a" />


### A7 — A7 group membership and smb permissions

<img width="1066" height="656" alt="A7-group-membership-and-smb-permissions" src="https://github.com/user-attachments/assets/404de1f6-fd1a-41a9-a3d1-9e9840cec462" />


### A8 — A8 shared folder test file

<img width="1060" height="604" alt="A8-shared-folder-test-file" src="https://github.com/user-attachments/assets/de484d43-21bb-424f-bc4d-8f270afa2ee6" />


### A9 — A9 remote access to shared folder
<img width="677" height="243" alt="A9-remote-access-to-shared-folder" src="https://github.com/user-attachments/assets/7860060c-0b16-4c23-b63a-883ee6bd98cc" />


## Evidence limits

Evidence: A1, A4-A9. Note: the screenshot set does not include the NTFS Security-tab permissions view or a post-restart domain-membership check.

## Skills demonstrated

- Azure VM administration
- Active Directory Domain Services
- DNS and domain-join troubleshooting
- Organizational units, users and security groups
- SMB file sharing and remote access verification

---
[Back to Arlette's GitHub profile](https://github.com/Montero814)

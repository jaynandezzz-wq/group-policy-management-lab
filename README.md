# Group Policy Management Lab

## Overview
Configured and tested Group Policy Objects (GPOs) in a virtual Active Directory environment. This lab simulates common help desk tasks such as enforcing security policies and troubleshooting policy application issues.

---

## Environment
- Windows Server 2022 (Domain Controller)
- Windows 10/11 Client (Domain Joined)
- VirtualBox / VMware

---

## Objectives
- Create and configure Group Policy Objects (GPOs)
- Apply policies to users and computers
- Verify policy application on client machines
- Troubleshoot when policies do not apply

---

## Configurations Performed

### 1. Password Policy
- Enforced minimum password length
- Enabled password complexity requirements

### 2. Account Lockout Policy
- Locked account after 3 failed login attempts
- Set lockout duration

### 3. User Restrictions
- Disabled access to USB Ports
- Enforced desktop environment restrictions

---

## Implementation Steps
1. Opened Group Policy Management Console (GPMC)
2. Created new Group Policy Object (GPO)
3. Linked GPO to appropriate Organizational Unit (OU)
4. Configured policy settings under:
   - Computer Configuration
   - User Configuration
5. Applied policy to domain users

---

## Screenshots
<img width="1306" height="966" alt="Screenshot 2026-04-29 122834" src="https://github.com/user-attachments/assets/a76aa984-538a-499d-80fb-5b1edfd6978d" />
<img width="1308" height="966" alt="Screenshot 2026-04-29 123503" src="https://github.com/user-attachments/assets/da7c6ba3-2ba9-4193-a5c7-2f68c508d0c6" />
<img width="1343" height="928" alt="Screenshot 2026-04-29 135628" src="https://github.com/user-attachments/assets/a3ae4a6b-cf99-4ef3-8379-b1d3ac877157" />



gpupdate /force

<div align="center">

# 🖥️ Windows Server Administration

### 🏢 Active Directory • 📋 Group Policy • 📁 File Sharing • 💾 FSRM

![Windows Server](https://img.shields.io/badge/Windows%20Server-2022-0078D4?style=for-the-badge&logo=windows&logoColor=white)
![Windows 10](https://img.shields.io/badge/Client-Windows%2010%20Pro-00A4EF?style=for-the-badge&logo=windows10&logoColor=white)
![VMware](https://img.shields.io/badge/VMware-Workstation-607078?style=for-the-badge&logo=vmware&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

</div>

---

## 📖 Overview

A hands-on lab project that builds a **centrally managed Windows Server 2022 environment** inside VMware Workstation. It covers directory services, policy-based configuration, secured file sharing with automatic drive mapping, and storage governance with File Server Resource Manager (FSRM). Every stage is documented with screenshots from the running lab.

📄 **Full report:** [report/Windows_Server_Administration_Project_Report.pdf](report/Windows_Server_Administration_Project_Report.pdf) &nbsp;|&nbsp; ✏️ [Editable Word version](report/Windows_Server_Administration_Project_Report.docx)

---

## 🧪 Lab Environment

| 🔧 Component | 📌 Details |
|---|---|
| 💻 Hypervisor | VMware Workstation |
| 🖥️ Server OS | Windows Server 2022 Standard (Evaluation), build 20348 |
| 🏛️ Domain Controller | WIN-C8L7I80N5J1 |
| 🌐 Domain | Kesav.local |
| 🧑‍💻 Client | Windows 10 Pro (computer object `COMP01`) |
| 🧩 Roles Installed | AD DS, DNS, DHCP, Remote Access (DirectAccess and VPN), Web Server (IIS), File and Storage Services |

---

## ✨ What Was Implemented

- 🏢 **Active Directory Domain Services:** promoted the server to a domain controller for `Kesav.local`
- 🗂️ **Organizational Units:** Infosys, Delloite, Google and Microsoft, each with Users, Computers and Servers child OUs (plus Printers under Google)
- 👥 **Users and Groups:** two user accounts, security groups (Accounting, HR, IT) and a distribution group (DL - IT)
- 🔗 **Domain Join:** Windows 10 client joined to the domain and placed in `Infosys > Computers`
- 📋 **Group Policy Objects:** Password Policy, Account Lockout Policy, Disable USB Storage, Desktop Wallpaper, Restrict Control Panel, Driver Mapping and Network Mapping
- 📁 **File Sharing:** `C:\SHARED` published with Read share permissions for Domain Users and read-only NTFS permissions for Users
- 🗺️ **Automatic Drive Mapping:** shared folder delivered to users as drive `I:` through Group Policy
- 💾 **FSRM:** 100 MB hard quota with an 85% warning, and an active file screen on `C:\SHARED`

---

## 🔐 Key Settings Shown in the Screenshots

| 🛡️ Area | ⚙️ Setting | ✅ Value |
|---|---|---|
| 🔑 Password Policy | Minimum length / complexity | 14 characters / Enabled |
| 🔑 Password Policy | Maximum password age | 91 days |
| 🚫 Account Lockout | Threshold / duration | 5 invalid attempts / 30 minutes |
| 🔌 Removable Storage | All classes: Deny all access | Enabled |
| 📂 Share Permission | Domain Users | Read |
| 📊 FSRM Quota | `C:\SHARED` | 100 MB, hard quota |
| 🧱 FSRM File Screen | `C:\SHARED` | Active screening |

---

## 📸 Screenshots

### 1️⃣ Installation and Roles
![Windows Server setup](screenshots/01_Windows_Server_Desktop.png)
![Server Manager](screenshots/02_Server_Manager_Roles.png)
![Roles installed](screenshots/03_AD_Domain.png)

### 2️⃣ Active Directory
![Organizational Units](screenshots/04_AD_Organizational_Units.png)
![Users and groups](screenshots/05_AD_User_Accounts_Security_Groups.png)

### 3️⃣ Group Policy
![Group Policy Management](screenshots/06_Group_Policy_Management.png)
![Client joined to domain](screenshots/07_Client_joined_domain.png)
![Policy restriction on client](screenshots/08_GPO_Application_Test.png)
![GPO links](screenshots/09_GPO_Configuration_Settings.png)
![GPO settings](screenshots/10_GPO_Application_Test.png)

### 4️⃣ File Sharing and Drive Mapping
![Share permissions](screenshots/11_Shared_Folder_Creation.png)
![NTFS permissions](screenshots/12_Folder_Share_NTFS_Permissions.png)
![Drive Maps preference](screenshots/13_Mapping_Drives.png)
![Mapped drive on client](screenshots/14_Network_Drive_Mapping.png)
![Network Mapping GPO](screenshots/15_GPO_Network_Drive_Configuration.png)
![Client mapped drive](screenshots/16_Client_Mapped_Drive.png)

### 5️⃣ File Server Resource Manager
![FSRM dashboard](screenshots/17_FSRM_Dashboard.png)
![Quota](screenshots/18_FSRM_Quota_Creation.png)
![File screen](screenshots/19_FSRM_File_Screen_Creation.png)

---

## 📦 Repository Structure

```
.
├── 📄 README.md
├── 📁 report/
│   ├── Windows_Server_Administration_Project_Report.pdf
│   └── Windows_Server_Administration_Project_Report.docx
└── 📁 screenshots/
    └── 01_Windows_Server_Desktop.png ... 19_FSRM_File_Screen_Creation.png
```

---

## 🎯 Skills Demonstrated

`🖥️ Windows Server 2022` `🏢 Active Directory` `🌐 DNS & DHCP` `📋 Group Policy` `🔐 NTFS & Share Permissions` `🗺️ GPO Drive Mapping` `💾 FSRM Quotas & File Screening` `☁️ Virtualisation (VMware)`

---

## 👤 Author

**CHAVALI KESHAVA GOPALU**
📧 kesavgopal70@gmail.com  💼 linkedin.com/in/chavali-keshava-gopalu-3562ab26a

---

<div align="center">

⭐ If you found this project useful, consider giving it a star!

*🧪 Built in an isolated virtual lab for learning purposes.*

</div>

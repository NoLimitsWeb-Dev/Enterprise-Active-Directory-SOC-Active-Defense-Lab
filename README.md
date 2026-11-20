# Enterprise-SOC-Home-Lab

## This project documents the architecture, deployment, and testing of a simulated enterprise Security Operations Center (SOC) home lab. Designed to replicate a small corporate Windows network, this environment demonstrates how to segment network traffic, collect deep endpoint telemetry, and automate threat mitigation against common cyberattacks.

## Core Lab Stack:

• Network Security & Routing: pfSense Firewall (WAN/LAN isolation)

• Identity & Access Management: Windows Server Active Directory Domain Services (AD DS)

• Endpoint Simulation: Domain-joined Windows 10/11 Workstation

• Endpoint Telemetry: Microsoft Sysmon (configured with community threat-hunting rules)

• Detection & Response: CrowdSec IPS & Windows Firewall Bouncer

---

### Let’s build this lab cleanly from scratch. To keep things manageable and avoid overwhelming with too many instructions at once, we will go one step at a time.

### Step 1: Download Your Software & ISO Files

Before opening VirtualBox, create a new folder on your computer named SOC_Lab_ISOs (make sure it is on a drive with at least 100 GB of free space) and download these four files into it:

1. Oracle VirtualBox + Extension Pack:
	
  • Go to virtualbox.org/wiki/Downloads and download Windows hosts (or your host OS) plus the VirtualBox Extension Pack.

<img width="1907" height="905" alt="Screenshot 2026-11-18 141919" src="https://github.com/user-attachments/assets/a3b9a7f5-61ad-49e7-bd3a-e810afc9bbc5" />

---

2. pfSense Community Edition (Firewall):

  • Go to pfsense.org/download and select:
	
    • Architecture: AMD64 (64-bit)
		
    • Installer: DVD Image (ISO) Installer
	
  • (Note: It downloads as a .gz compressed file. Once downloaded, right-click it and extract it using Windows or 7-Zip until you have the .iso file).

<img width="1900" height="917" alt="Screenshot 2026-11-18 142106" src="https://github.com/user-attachments/assets/c9ab8d8b-b990-4b9a-b520-e043a680c192" />
<img width="1912" height="877" alt="Screenshot 2026-11-18 142947" src="https://github.com/user-attachments/assets/f7b70932-6e60-47f4-9ad9-28e5fec4fa42" />

---

3. Windows Server 2022 Evaluation (Active Directory):

  • Search for Microsoft Evaluation Center Windows Server 2022, fill out the quick form, and download the 64-bit ISO (English).

<img width="1898" height="907" alt="Screenshot 2026-11-18 193002" src="https://github.com/user-attachments/assets/e0e1aa57-e9a0-4c15-bd5e-d509e77a59b9" />

---

4. Windows 10 or 11 Enterprise Evaluation (Workstation):

  • On the same Microsoft Evaluation Center site, download the Windows 10 Enterprise or Windows 11 Enterprise 64-bit ISO. (Tip: Windows 10 Enterprise runs slightly lighter on RAM than Windows 11).

<img width="1889" height="796" alt="image" src="https://github.com/user-attachments/assets/218a92ac-b325-40bf-996b-56fd4baea334" />

### Step 2: Install VirtualBox

1. Run the VirtualBox installer you downloaded and click Next through the default options until it finishes.

2. Open VirtualBox, go to File > Tools > Extension Pack Manager (or double-click the Extension Pack file you downloaded), and install it.

---

### Note: Every single file we need is now downloaded and ready:

* Windows Disc Image File (~4.78 GB) is right at the top alongside,

* SERVER_EVAL_x64FRE_en-us (~4.93 GB),

* My extracted netgate-installer folder,

* And my VirtualBox installers.

Now we are ready to start building inside VirtualBox:

<img width="998" height="695" alt="image" src="https://github.com/user-attachments/assets/c81ec1cc-4397-4710-a187-30c79ddf1df3" />

---

### Step 1: Install VirtualBox & Extension Pack (If not already done)

1. Double-click VirtualBox-7.2.22-175245-Win and complete the installation wizard.

<img width="614" height="484" alt="image" src="https://github.com/user-attachments/assets/699caa65-d914-4d24-a7ce-c36cce07bb61" />
<img width="615" height="487" alt="image" src="https://github.com/user-attachments/assets/1a8f20d4-7ff0-47c2-a8a7-a3327919f06a" />
<img width="610" height="483" alt="image" src="https://github.com/user-attachments/assets/c49058b1-17d3-4695-9cca-5c3ca6685205" />
<img width="611" height="480" alt="image" src="https://github.com/user-attachments/assets/7671f5b4-00c2-472e-aea5-ec3ccf334793" />
<img width="609" height="492" alt="image" src="https://github.com/user-attachments/assets/898dc645-ad0c-4dbc-9804-ab98026d8281" />
<img width="947" height="934" alt="image" src="https://github.com/user-attachments/assets/3d4bd60f-153c-49f3-acaf-d4beabf4ad1a" />

2. Double-click Oracle_VirtualBox_Extension_Pack-7.2... (the VBOX-EXTPACK File, NOT the zip folder) and click Install > I Agree.

<img width="954" height="901" alt="image" src="https://github.com/user-attachments/assets/bec0b032-a916-4c66-9b13-3d505c6c6890" />
<img width="957" height="834" alt="image" src="https://github.com/user-attachments/assets/c27cdb37-e7c4-46ce-91de-0abc17d70805" />

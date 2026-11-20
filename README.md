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

---

2. Double-click Oracle_VirtualBox_Extension_Pack-7.2... (the VBOX-EXTPACK File, NOT the zip folder) and click Install > I Agree.

<img width="954" height="901" alt="image" src="https://github.com/user-attachments/assets/bec0b032-a916-4c66-9b13-3d505c6c6890" />
<img width="957" height="834" alt="image" src="https://github.com/user-attachments/assets/c27cdb37-e7c4-46ce-91de-0abc17d70805" />

---

### Step 2: Create the pfSense Firewall Virtual Machine

### Open Oracle VirtualBox and set up your firewall first:

1. Click New (blue starburst icon):

<img width="950" height="926" alt="image" src="https://github.com/user-attachments/assets/f9dfba1d-8565-4bac-b996-26969efa99b6" />

	• Name: pfSense
	
	• ISO Image: Click the dropdown > Other... > open the netgate-installer-v1.2-RELEASE-amd6... File folder > select the .iso file inside.

<img width="1008" height="955" alt="image" src="https://github.com/user-attachments/assets/2818d898-1c28-424e-a027-9d23155349f0" />

	• Check Skip Unattended Installation (if visible) and click Next.

2. Hardware:
	
	• Base Memory: 2048 MB (2 GB)
	
	• Processors: 1 CPU (or 2)
	
	• Click Next.

<img width="1018" height="512" alt="image" src="https://github.com/user-attachments/assets/ab659ad4-5b72-484b-9a00-2c32d1b02db6" />

3. Hard Disk:
	
	• Keep Create a Virtual Hard Disk Now selected, set size to 20.00 GB, click Next, then Finish.

<img width="1000" height="509" alt="image" src="https://github.com/user-attachments/assets/c30eb338-93cf-43af-83dd-b3fdab906f69" />

4. Open Settings & Configure Both Network Adapters:
	
* Make sure pfSense is selected on the left, then click the yellow Settings gear icon at the top.
* (Quick OS Type fix): In General > Basic.
* Click the OS dropdown (currently showing Other) and select BSD.
• Click the OS Version dropdown (currently showing Other/Unknown) and select FreeBSD (64-bit).

<img width="962" height="632" alt="image" src="https://github.com/user-attachments/assets/3e2412a6-779c-4ce4-8df5-bfde19754695" />

* Configure Your 2 Network Adapters: 

	• Look at the left sidebar and click Network (the blue monitor icon right below Audio).

	• Adapter 1 (WAN): Keep Enable Network Adapter checked and set Attached to: to NAT.

<img width="969" height="648" alt="image" src="https://github.com/user-attachments/assets/c3b382aa-f7f3-4dea-91d8-e9e64d2c228a" />


Switch to Expert Mode to Add Adapter 2

1. Look at the very top-left corner of this window (right next to the purple Basic tab) and click Expert.

2. Now you will see Adapter 1, Adapter 2, Adapter 3, Adapter 4 tabs under Network:
	
	• Leave Adapter 1 set to NAT.
	
	• Click the Adapter 2 tab, check Enable Network Adapter, set Attached to: to Intel PRO/1000 MT Desktop, and type SOC_LAN into the Name box.

<img width="964" height="652" alt="image" src="https://github.com/user-attachments/assets/9e607728-6fce-426b-a069-256fb2671fbc" />

### Clear the Display Warning

• Click Display in the left sidebar (right below System).

• On the Screen tab, change the Graphics Controller dropdown to VMSVGA.

• Notice that the yellow "Invalid settings detected" warning at the bottom will immediately disappear.

<img width="963" height="644" alt="image" src="https://github.com/user-attachments/assets/00a693ce-b8d9-428c-91c0-72b8555a6ac4" />

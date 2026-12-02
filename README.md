# Enterprise Active Directory SOC & Active Defense Lab

## This project demonstrates the end-to-end design, deployment, and validation of an enterprise **Security Operations Center (SOC) & Active Defense Lab**. Built inside an isolated VirtualBox network, the environment simulates a corporate Active Directory domain (`corp.local`) protected by network segmentation, host-level kernel telemetry (**Sysmon**), and autonomous threat detection and remediation (**CrowdSec Security Engine + Windows Firewall Bouncer**).

To validate both **automated containment (SOAR)** and **manual threat hunting**, adversarial attack simulations mapped to the **MITRE ATT&CK framework** (`T1110.001`, `T1059.001`, and `T1018`) were executed and investigated across cloud dashboards and raw Windows Event Logs.

---

All virtual machines operate inside an isolated `SOC_LAN` internal network managed by a **pfSense** perimeter gateway.

```
                       [ Internet / WAN ]
                               │
                     ┌─────────┴─────────┐
                     │      pfSense      │
                     │   Perimeter GW    │
                     │    192.168.1.1    │
                     └─────────┬─────────┘
                               │  SOC_LAN (192.168.1.0/24)
            ┌──────────────────┴──────────────────┐
            │                                     │
  ┌─────────┴─────────┐                 ┌─────────┴─────────┐
  │       AD-DC       │                 │   WIN10-CLIENT    │
  │ WIN-HLFTB63T3VI   │                 │  Workstation VM   │
  │   192.168.1.10    │                 │   192.168.1.101   │
  ├───────────────────┤                 ├───────────────────┤
  │ • Active Directory│                 │ • Domain-Joined   │
  │ • DNS (corp.local)│                 │   (corp.local)    │
  │ • Sysmon64        │                 │ • User: max.lee   │
  │ • CrowdSec Engine │                 │ • Sysmon64        │
  │ • Firewall Bouncer│                 │                   │
  └─────────┬─────────┘                 └───────────────────┘
            │
            ▼ (Cloud Telemetry & Alert Sync)
  ┌───────────────────┐
  │ CrowdSec Console  │
  │  app.crowdsec.net │
  └───────────────────┘
```

---

### Asset Inventory

| Hostname | Role | Operating System | IP Address | Key Services & Security Agents |
| :--- | :--- | :--- | :--- | :--- |
| **`pfSense`** | Perimeter Firewall & Router | FreeBSD / pfSense | `192.168.1.1` | DHCP, NAT, `SOC_LAN` Segmentation |
| **`AD-DC`** (`WIN-HLFTB63T3VI`) | Primary Domain Controller | Windows Server 2022 | `192.168.1.10` | AD DS (`corp.local`), DNS, Sysmon, CrowdSec Engine, Windows Firewall Bouncer |
| **`WIN10-CLIENT`** | Corporate Endpoint | Windows 10 Enterprise | `192.168.1.101` | Domain-Joined Workstation, Sysmon (`SwiftOnSecurity` ruleset) |

---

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

---

### Note: Every single file we need is now downloaded and ready:

* Windows Disc Image File (~4.78 GB) is right at the top alongside,

* SERVER_EVAL_x64FRE_en-us (~4.93 GB),

* My extracted netgate-installer folder,

* And my VirtualBox installers.

Now we are ready to start building inside VirtualBox:

<img width="998" height="695" alt="image" src="https://github.com/user-attachments/assets/c81ec1cc-4397-4710-a187-30c79ddf1df3" />

---
---

## Phase 1:
---

### Install VirtualBox

1. Run the VirtualBox installer you downloaded and click Next through the default options until it finishes.

2. Open VirtualBox, go to File > Tools > Extension Pack Manager (or double-click the Extension Pack file you downloaded), and install it.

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

<img width="963" height="634" alt="image" src="https://github.com/user-attachments/assets/3da1fe00-b909-4c2b-80e8-4453d81d46a7" />

### Clear the Display Warning

• Click Display in the left sidebar (right below System).

• On the Screen tab, change the Graphics Controller dropdown to VMSVGA.

• Notice that the yellow "Invalid settings detected" warning at the bottom will immediately disappear.

<img width="963" height="644" alt="image" src="https://github.com/user-attachments/assets/00a693ce-b8d9-428c-91c0-72b8555a6ac4" />

---

### Boot pfSense

• Click the green Start arrow on the main VirtualBox window to launch your pfSense installer!

<img width="954" height="954" alt="image" src="https://github.com/user-attachments/assets/5bbb36d0-7cc4-4439-85bb-798c9022c519" />

1. Boot Menu: A pfSense boot screen will count down from 3 seconds (or press Enter to boot immediately).

2. Copyright Screen: Press Enter to accept the Netgate copyright/trademark notice.

<img width="971" height="809" alt="image" src="https://github.com/user-attachments/assets/fba954a0-d84a-4f00-86e5-2ab08f75d6ab" />

3. Install Wizard: Follow the text prompts using the arrow keys and Enter (note: your mouse won't work inside the text installer—use Arrow keys, Tab, Spacebar to select options, and Enter to confirm):

<img width="967" height="778" alt="image" src="https://github.com/user-attachments/assets/c75aade7-540c-4027-8acc-4f7715a4fea3" />

<img width="716" height="427" alt="image" src="https://github.com/user-attachments/assets/0f9c08b3-a81b-437f-a90e-36a22b787f5a" />

---

<img width="706" height="410" alt="image" src="https://github.com/user-attachments/assets/c7e4fc13-cdf3-47e6-aecf-863c9698e3df" />

### Exact Keystrokes Right Now

1. Click inside the blue window (if needed) and press the Down Arrow key once so em1 (em1 08:00:27:90:da:33 (active)) is highlighted in blue.

2. Press Enter to confirm [ OK ].

3. On the LAN IP Setup screen that follows: Keep the default LAN IP settings (usually 192.168.1.1 with a /24 subnet mask and DHCP server enabled) and press Enter on >>> Continue.

---

<img width="721" height="402" alt="image" src="https://github.com/user-attachments/assets/a8cecae9-4f46-40ea-a4bc-00192b1f1943" />

Press Enter right now on >>> Continue!

Every single setting on this LAN (em1) Network Mode Setup screen is already configured properly for your SOC lab:

• IP Address: 192.168.1.1/24 (your pfSense firewall gateway IP)

• DHCPD Enabled: true (automatically assigns IP addresses to your Windows Workstation later)

• DHCP Range: 192.168.1.100 – 192.168.1.199 (leaving .2 through .99 wide open for static IPs like 192.168.1.10 for your Active Directory Domain Controller!)

---

<img width="707" height="403" alt="image" src="https://github.com/user-attachments/assets/94543f27-ea13-4523-a778-de940de614f8" />

1. Left-click once inside the gray box so VirtualBox captures your keyboard.
2. Press Enter (since [ Continue ] is already highlighted in blue at the bottom left).
3. Wait a few seconds as the installer initializes the network connection and reaches out to Netgate's servers to fetch the software packages.

---

<img width="715" height="396" alt="image" src="https://github.com/user-attachments/assets/298e2ea2-814e-4641-8fe6-4a36c306f686" />

1. Left-click once inside the gray box so VirtualBox captures your keyboard.
2. Press Enter to select [ Install CE ].
3. On the next screen (Disk / Partitioning Setup):
	
	• Choose Auto (ZFS) (or default recommended partitioning) and press Enter.
	
	• When shown your 20 GB virtual hard drive (ada0), press Spacebar to select it (an asterisk * will appear next to ada0), then press Enter.
	
	• Confirm YES when it warns that the virtual disk will be erased, and let it download and install pfSense CE.

---

<img width="709" height="400" alt="image" src="https://github.com/user-attachments/assets/586158df-bbe9-4df6-bfe9-815230204ee2" />

1. Left-click once inside the gray box so VirtualBox captures your keyboard.

2. Press Enter to confirm [ OK ].

---

<img width="720" height="405" alt="image" src="https://github.com/user-attachments/assets/1cacfdd2-2af9-43b2-b05c-4324040b1909" />

3. On the next screen (Disk Selection):

	• You will see your virtual hard drive (ada0).
	
	• Press Spacebar so an asterisk * appears next to ada0, then press Enter.

---

4. Final Warning: Select YES to erase the virtual disk and start the installation.

<img width="712" height="380" alt="image" src="https://github.com/user-attachments/assets/0061f483-df6c-4541-bad5-fe2f6d48e674" />

---

1. Left-click once inside the gray box so VirtualBox captures your keyboard.

2. Press Enter to confirm [ OK ] and begin downloading and installing pfSense CE 2.9.2.

<img width="718" height="397" alt="image" src="https://github.com/user-attachments/assets/27796f4f-0990-4767-922a-c0a2723d4663" />

3. Wait for Installation to Complete: You will see package download and extraction progress bars for a couple of minutes.

<img width="686" height="373" alt="image" src="https://github.com/user-attachments/assets/5c155641-d370-4284-9594-f8d25828b486" />

4. Before Rebooting: When the installation finishes and displays the [ Reboot ] screen, go to the top VirtualBox menu bar and click Devices > Optical Drives > Remove disk from virtual drive (so it boots from your new virtual hard drive instead of restarting the installer), then press Enter to reboot.

<img width="708" height="396" alt="image" src="https://github.com/user-attachments/assets/cf471fc4-f187-4336-b264-7fe26d47acb1" />
<img width="1241" height="783" alt="image" src="https://github.com/user-attachments/assets/a3f6ba7a-deb4-45e1-a69d-04603cff226e" />
<img width="719" height="412" alt="image" src="https://github.com/user-attachments/assets/a6347481-358b-45ea-bc88-8553beca7a28" />

* Click Force Unmount

---
	
## Configuration

Now, the server is powered on with the new system. 

<img width="677" height="401" alt="image" src="https://github.com/user-attachments/assets/fc82ea3f-4e21-4b86-98ce-7e0f9b9988ff" />

Look at your screen:

• WAN (wan) -> em0 -> v4/DHCP4: 10.0.2.15/24 (Connected to VirtualBox NAT for internet)

• LAN (lan) -> em1 -> v4: 192.168.1.1/24 (Connected to SOC_LAN as your isolated gateway)

Lets leave my pfSense VM running minimized in the background—it is now acting as the live router and firewall for your SOC lab!

---

## Phase 2:
---

### Step 1: Create & Install Windows Server (Active Directory Domain Controller)

Now lets go back to my main VirtualBox Manager window and create your Domain Controller VM:

1. Click New (blue icon at the top):

	• Name: AD-DC
	
	• ISO Image: Click the dropdown > Other... > select SERVER_EVAL_x64FRE_en-us.iso from your SOC_Lab_ISOs folder.

	<img width="937" height="574" alt="image" src="https://github.com/user-attachments/assets/e21b7281-244b-4033-9ac5-6d9321cfa81e" />
	<img width="1201" height="680" alt="image" src="https://github.com/user-attachments/assets/0a94d8f2-6df6-4f8b-8b86-c297d5389e3c" />
	<img width="1200" height="693" alt="image" src="https://github.com/user-attachments/assets/e49de47f-6d0a-4da9-9656-417de4f19c57" />

	• Important: Check the box for Skip Unattended Installation (so VirtualBox lets you pick the full Desktop Experience GUI instead of the command-line-only Server Core!).
	
	• Click Next.

2. Click > Specify virtual hardware to expand it:

	• Set Base Memory to 4096 MB.
	
	• Set Processors to 2.

3. Click > Specify virtual hard disk to expand it:

	• Set Disk Size to 50.00 GB.

<img width="1197" height="685" alt="image" src="https://github.com/user-attachments/assets/ac70d8bb-8273-471b-bd6d-e5e08fe9094b" />

4. Click Finish at the bottom right.

---

### Step 2:

1. Switch Network to SOC_LAN:

	• Back on the main VirtualBox window, make sure AD-DC is highlighted on the left and click Settings (yellow gear icon) > Network.
	
	• On Adapter 1, change Attached to: from NAT to Internal Network.
	
	• Select SOC_LAN from the Name dropdown so it connects directly behind your pfSense firewall.

	<img width="969" height="642" alt="image" src="https://github.com/user-attachments/assets/e5a9dcf1-9b7e-4588-808c-0a931c59e268" />

	• Click OK to save.

2. Start AD-DC: Click the green Start arrow at the top of VirtualBox.

* During Windows Setup:

	• Press any key quickly if "Press any key to boot from CD or DVD..." appears.

	<img width="1020" height="862" alt="image" src="https://github.com/user-attachments/assets/b69b33e1-ff7c-4159-8a8c-d06399e147e8" />
	
	• Click Next > Install now.

	<img width="619" height="453" alt="image" src="https://github.com/user-attachments/assets/74e202e3-b3ce-4d06-ab34-37eda240f12c" />

3. Select Operating System (Crucial Step):
<img width="629" height="481" alt="image" src="https://github.com/user-attachments/assets/53e1983d-0da6-45be-846c-663ebc9c1778" />

	• Highlight Windows Server 2022 Standard Evaluation (Desktop Experience) (the second option on the list) and click Next.
	
	• (Make sure you pick the one with (Desktop Experience) in parentheses so you get the full graphical desktop!).

4. Accept License Terms: Check I accept the Microsoft Software License Terms and click Next.

<img width="636" height="481" alt="image" src="https://github.com/user-attachments/assets/0a7fd8a3-73c9-45ad-9e18-f0e94b5206f2" />

5. Installation Type: Click Custom: Install Microsoft Server Operating System only (advanced) (the bottom option).

<img width="632" height="468" alt="image" src="https://github.com/user-attachments/assets/bb2c3bee-4c39-46a7-b9bf-177270eb264d" />

6. Select Drive: Your 50.0 GB unallocated drive is already highlighted—simply click Next to begin copying files.

<img width="634" height="482" alt="image" src="https://github.com/user-attachments/assets/962545c0-f0b6-415c-beff-4d5e870dab64" />

7. Set Administrator Password: After it installs and reboots (~5–10 minutes), it will ask you to create a strong password for the Administrator account (e.g., P@ssw0rd123!—save it somewhere handy, as you will need it when joining your workstation to the domain!).
<img width="831" height="353" alt="image" src="https://github.com/user-attachments/assets/27362d82-58ba-4435-9083-2df4dba5ba9f" />

8. Send Ctrl+Alt+Del: On the lock screen, click Input > Keyboard > Insert Ctrl-Alt-Del in the top VirtualBox menu bar (or press Right Ctrl + Delete on your keyboard).

9. Sign In: Type your new password and press Enter.

<img width="1019" height="873" alt="image" src="https://github.com/user-attachments/assets/9b800fb3-de13-43d3-ac1c-b4945e093255" />

10. (Optional but super helpful): Once the desktop loads, install VirtualBox Guest Additions so your screen resizes smoothly and you can copy-paste commands:
	
	• Click Devices > Insert Guest Additions CD image... in the top VirtualBox menu bar.

<img width="786" height="590" alt="image" src="https://github.com/user-attachments/assets/0011c6f1-843c-4b09-93d9-4ea5ce50b145" />
<img width="782" height="572" alt="image" src="https://github.com/user-attachments/assets/014f1913-e372-4353-b6fd-8db509445781" />
<img width="1019" height="870" alt="image" src="https://github.com/user-attachments/assets/f766ea4d-62a5-446d-8923-2ff0c3dfdd3a" />	

• Open File Explorer inside Windows Server, click This PC, open the CD Drive (D:) VirtualBox Guest Additions, double-click VBoxWindowsAdditions.exe, click Next > Next > Install, and reboot when prompted.

---

### Sequence to Finish & Start Active Directory Setup

1. Set Your Static IP (192.168.1.10):

	• Press Win + R, type ncpa.cpl, and press Enter.
	
	• Right-click Ethernet > Properties > double-click Internet Protocol Version 4 (TCP/IPv4).
	
	• Select Use the following IP address and enter:
	
	• IP address: 192.168.1.10

	• Subnet mask: 255.255.255.0
	
	• Default gateway: 192.168.1.1
		
	• Preferred DNS server: 127.0.0.1
	
	• Click OK > OK.

<img width="1012" height="872" alt="image" src="https://github.com/user-attachments/assets/e6e54f49-79cc-4241-a3c6-50e0db6f5349" />

---

### Step 1: Install the Active Directory Domain Services (AD DS) Role

1. Open Server Manager (it usually opens automatically, or click the Start button and click Server Manager).

<img width="1666" height="975" alt="image" src="https://github.com/user-attachments/assets/ea3b7b03-0e65-4b60-a5b5-be7264b55ea2" />

2. Click Add roles and features in the middle of the dashboard (or click Manage at the top right > Add Roles and Features).

3. Click Next three times (skipping Before you begin, Installation Type, and Server Selection—verify your server shows 192.168.1.10 on the Server Selection screen).

<img width="784" height="558" alt="image" src="https://github.com/user-attachments/assets/475291be-8072-4132-8163-eb092efd57cd" />
<img width="781" height="556" alt="image" src="https://github.com/user-attachments/assets/34b82168-6536-4538-a00c-8d6d501bf3f3" />
<img width="781" height="561" alt="image" src="https://github.com/user-attachments/assets/d36ebd8a-95a3-46bc-84c1-9653c17715e7" />

4. On the Server Roles screen, check the box next to Active Directory Domain Services.

5. Click Add Features > click Next > > Next > > Next > > Install..

<img width="788" height="559" alt="image" src="https://github.com/user-attachments/assets/a227cabd-9082-417b-94f9-c7479613ad98" />

---

<img width="781" height="562" alt="image" src="https://github.com/user-attachments/assets/e09572bd-34fe-44d8-b635-156ac332e58a" />

Click the blue text **Promote this server to a domain controller** right in the middle of the white box (directly under Active Directory Domain Services and Additional steps are required to make this machine a domain controller).

1. Deployment Configuration: Select Add a new forest, type corp.local in the Root domain name field, and click Next.

<img width="758" height="561" alt="image" src="https://github.com/user-attachments/assets/5748be13-e3f6-4f45-978a-00b303bb2d1e" />

2. Domain Controller Options: Enter a DSRM password (you can reuse your Administrator password) and click Next.

<img width="759" height="567" alt="image" src="https://github.com/user-attachments/assets/f6a5b335-358f-4af4-a4a7-c8cad5cbe25d" />

3. DNS & NetBIOS Options: Click Next on DNS Options, wait for CORP to populate on Additional Options, and click Next.

<img width="759" height="559" alt="image" src="https://github.com/user-attachments/assets/b2c0463d-ce6d-49e6-be10-6907c8ced314" />

4. Paths: Leave the default database/log folders as they are and click Next >.

<img width="757" height="555" alt="image" src="https://github.com/user-attachments/assets/337574bf-ab55-40c9-a051-956f2501884f" />

5. Review Options: Click Next >.

<img width="756" height="562" alt="image" src="https://github.com/user-attachments/assets/f213ed29-9000-4909-a1d4-97e787387162" />

6. Prerequisites Check: Wait a few seconds for the check to complete—once you see the green checkmark "All prerequisite checks passed successfully", click Install (you can safely ignore any yellow warning triangles).

<img width="755" height="557" alt="image" src="https://github.com/user-attachments/assets/76f78095-5133-4b29-bcc3-122a5b1edda7" />

7. Automatic Reboot: The server will configure Active Directory and restart automatically. Once it finishes rebooting, log in as CORP\Administrator!

<img width="768" height="564" alt="image" src="https://github.com/user-attachments/assets/af6d83f7-f006-4b23-a979-6163181e1ac5" />


### Quick 15-Second DNS Check

1. Double-click Forward Lookup Zones right in the middle pane (or click the small > arrow next to WIN-HLFTB63T3VI on the left, then expand Forward Lookup Zones).

2. Confirm you see corp.local and _msdcs.corp.local.

3. (Optional Best Practice): Double-click Forwarders in that same list, click Edit..., and add 192.168.1.1 (your pfSense firewall) or 8.8.8.8. That ensures any domain-joined Windows machines can resolve external websites cleanly through your Active Directory DNS server!

4. Close DNS Manager (X at top right).

<img width="753" height="522" alt="Screenshot 2026-11-20 143834" src="https://github.com/user-attachments/assets/597beb45-f5d2-46a2-93c8-b9289c853a17" />

### NOTE:

I had a configuration error earlier, when configuring the DNS, because of that minor DNS timeout warning we spotted during Domain Controller promotion, the DNS Server service finished installing after promotion, so the corp.local Active Directory-integrated DNS zone wasn't created yet.

Without that corp.local DNS zone, our Windows 10 Workstation won't be able to find the Domain Controller when joining the domain. We can fix this automatically in 15 seconds using two commands!

### How to Automatically Rebuild Your corp.local DNS Zone

1. Open Command Prompt as Administrator:
	
	• Click the Start button (or press the Windows key), type cmd, right-click Command Prompt, and click Run as administrator.

2. Run These Two Commands in Order:
	
	• First, create the Active Directory-integrated corp.local zone (and _msdcs.corp.local):cmd

```dnscmd /ZoneAdd corp.local /DsPrimary```


• Second, tell Active Directory's Netlogon and DNS services to automatically register all domain controller SRV and A records into that new zone:cmd

```
nltest /dsregdns
ipconfig /registerdns
```

<img width="972" height="514" alt="Screenshot 2026-11-20 144943" src="https://github.com/user-attachments/assets/cd8950fb-6fb8-49dd-98c0-f1bc3a6513ac" />

3. Verify in DNS Manager:
	• Switch back to your DNS Manager window, right-click Forward Lookup Zones on the left, and click Refresh (or press F5).
	• Expand Forward Lookup Zones—you will now see corp.local with _ldap, _kerberos, and your Domain Controller's IP (192.168.1.10) populated inside!

<img width="752" height="525" alt="Screenshot 2026-11-20 145700" src="https://github.com/user-attachments/assets/1b394650-9cca-4994-a833-0a2eaeb80710" />

### Quick Wrap-Up of Phase 2: Create a Regular Domain User

Before we spin up our Windows 10 Workstation, lets create a regular employee account (max.lee) so you can test realistic user logins and attacks later:

1. Click Server Manager, and click Tools (top right) > Active Directory Users and Computers.

2. Expand corp.local, right-click Users > New > User.

<img width="1263" height="825" alt="image" src="https://github.com/user-attachments/assets/0d020d9b-4dc2-4580-8729-4315e263acfe" />

3. Enter First name: Max, Last name: Lee, User logon name: max.lee, click Next.

<img width="435" height="380" alt="image" src="https://github.com/user-attachments/assets/7fb036ad-b42f-415d-95bb-174d8c2f376a" />

4. Set a password (e.g., User@2026!), uncheck User must change password at next logon, check Password never expires, and click Next > Finish.

<img width="431" height="372" alt="image" src="https://github.com/user-attachments/assets/12b08aa2-a680-4939-8f23-461ac363e139" />
<img width="436" height="379" alt="image" src="https://github.com/user-attachments/assets/2bde1dfd-ad27-40f9-94be-d6dd536527bf" />

---

## Phase 3: 
---

### Create & Install Your Windows 10 Workstation (Win10-Client)

Now open your main VirtualBox Manager window (leaving pfSense and AD-DC running in the background) to build your employee workstation:

1. Click New:
	• Name: Win10-Client
	• ISO Image: Select your Windows.iso (4.78 GB) from your SOC_Lab_ISOs folder.
	• Important: Uncheck Proceed with Unattended Installation so Windows lets you click "Domain join instead" during setup (skipping Microsoft Account prompts).

<img width="1210" height="887" alt="image" src="https://github.com/user-attachments/assets/6c6906de-8c59-40c3-9a33-b52f77718436" />

2. Hardware & Storage:
	• Base Memory: 4096 MB (4 GB) | Processors: 2 CPUs | Hard Disk: 40.00 GB > click Finish.

<img width="1196" height="683" alt="image" src="https://github.com/user-attachments/assets/fcbf1e8c-70cf-47c9-887e-39f124c8ddcb" /><img width="1200" height="678" alt="image" src="https://github.com/user-attachments/assets/1dfe89bc-2503-4096-83a3-ef98c161bc64" />

<img width="955" height="937" alt="image" src="https://github.com/user-attachments/assets/87842998-d558-46d0-b265-ed5e557a344c" />

3. Configure Settings Before Starting:
	• Select Win10-Client > Settings:
	• Display: Set Video Memory to 128 MB (keep 3D Acceleration unchecked).
<img width="958" height="636" alt="image" src="https://github.com/user-attachments/assets/903607e8-0b36-4885-b814-55e60333a063" />

	• Storage: Click Win10-Client.vdi and check Solid-state Drive.
<img width="969" height="640" alt="image" src="https://github.com/user-attachments/assets/2b23c43e-54be-4d2e-9264-cba81323fe6c" />

	• Network: Set Adapter 1 (Attached to:) to Internal Network -> SOC_LAN.
<img width="959" height="640" alt="image" src="https://github.com/user-attachments/assets/184fcf28-0ba9-47a1-a5f8-f1319113cf56" />

	• Click OK, then click Start to begin installing Windows 10!


### Quick Guide Through Windows 10 Setup

1. Boot from DVD: Press any key quickly if "Press any key to boot from CD or DVD..." appears.

<img width="1021" height="863" alt="image" src="https://github.com/user-attachments/assets/6f7c7537-7cbb-45fd-a053-aea3fe025371" />
2. Start Setup: Click Next > Install now > click "I don't have a product key" at the bottom if prompted.

<img width="1022" height="873" alt="image" src="https://github.com/user-attachments/assets/8e657b06-29d7-4f70-91ae-84792a27a644" />
<img width="1015" height="872" alt="image" src="https://github.com/user-attachments/assets/6ca55fcc-ff63-467b-b57a-8e68cc11afb4" />

3. Select OS Edition: Pick Windows 10 Pro (or Windows 10 Enterprise—do not pick Home, since Home cannot join an Active Directory domain!) and click Next.

<img width="1023" height="875" alt="image" src="https://github.com/user-attachments/assets/8453ada8-615e-49fc-bc70-315275a64aa0" />

4. Install: Accept the license terms, click Custom: Install Windows only (advanced), select your 40 GB drive, and click Next.

<img width="635" height="473" alt="image" src="https://github.com/user-attachments/assets/8dff4857-3262-4a20-9801-9453dab5b4b5" /><img width="632" height="478" alt="image" src="https://github.com/user-attachments/assets/eea70456-ff0d-40bf-bc24-ccd235d34f40" /><img width="644" height="486" alt="image" src="https://github.com/user-attachments/assets/3fad6a47-5088-4208-a586-c46679513523" />

<img width="641" height="476" alt="image" src="https://github.com/user-attachments/assets/c8c44d46-2478-4cf5-a053-e46419556b2a" />

5. Account Setup (After Reboot):

* Do NOT press any key if "Press any key to boot from CD or DVD..." flashes during startup.
* Select your Region and Keyboard layout (click Skip on the second keyboard prompt).

<img width="1021" height="870" alt="image" src="https://github.com/user-attachments/assets/7295dc73-2c0f-4664-ba49-6a56ec8e297e" />

* When asked "How would you like to set up?", pick Set up for an organization > look at the bottom-left corner and click Domain join instead.

<img width="1013" height="876" alt="image" src="https://github.com/user-attachments/assets/5e62c10c-456e-461d-a4b9-abcc11c06ac9" />

6. Skip Microsoft Account Sign-In: On the next screen ("Sign in with Microsoft"), look at the bottom-left corner and click Domain join instead.

<img width="1029" height="868" alt="image" src="https://github.com/user-attachments/assets/4ebf9cf5-6818-4e55-8615-970bae96ad6c" />

7. Create Local Admin Account:
	
	• Type localadmin as the username and click Next.
	
	• Set a simple password (e.g., Admin@2026!) and answer the three quick security questions.

<img width="1021" height="868" alt="image" src="https://github.com/user-attachments/assets/943e1b80-d3ca-41a6-afe1-5e3dd1f30192" />

8. Click Not now (the gray button next to Accept), and Windows 10 will finish preparing your desktop in about 30 seconds!

<img width="1020" height="867" alt="image" src="https://github.com/user-attachments/assets/4a3f65c6-3181-494c-89b0-b423eedd7882" />

9. Click Accept at the bottom right (and click Not now if Cortana pops up right after), and your Windows 10 desktop will load in about 30 seconds!

<img width="1022" height="871" alt="image" src="https://github.com/user-attachments/assets/10d06fca-674a-4b44-9f9d-56d7a7e0be4d" />
<img width="1022" height="882" alt="image" src="https://github.com/user-attachments/assets/7516dfa7-ed26-49f4-a1fa-078f6f9cb387" />

### Win10-Client is officially on the desktop! 

* Click Maybe later on that Edge popup in the bottom-right corner.
<img width="1032" height="868" alt="image" src="https://github.com/user-attachments/assets/cb00deba-b6cd-4e02-9d5d-2d55eb66082c" />

---

### Now that all three machines are running, the next phase is joining Win10-Client to corp.local and installing Sysmon + CrowdSec to turn your machines into a monitored SOC lab.

<img width="1907" height="1008" alt="image" src="https://github.com/user-attachments/assets/f2c183b2-c2cd-4c75-8a21-bbd312ad7539" />

Before installing security telemetry, make sure Win10-Client is officially joined to your corp.local domain so Active Directory authentication events and endpoint logs tie together cleanly.

### Finish Joining Win10-Client to corp.local 

1. Set DNS on Win10-Client:
	
	• Open Run and type: ncpa.cpl > right-click Ethernet > Properties > IPv4 > set Preferred DNS server to 192.168.1.10 > click OK > OK.

<img width="1019" height="867" alt="image" src="https://github.com/user-attachments/assets/07695251-15fa-49fd-a165-ada72382d850" />

2. Join Domain:

	• Open Run and type: sysdm.cpl and Enter <img width="417" height="470" alt="image" src="https://github.com/user-attachments/assets/a0b90d94-a1fb-405e-bdf3-9aac4ac2f99e" />
> click Change... > rename computer to WIN10-CLIENT, select Domain, enter corp.local, and authenticate with Administrator and your AD-DC password.

<img width="326" height="424" alt="image" src="https://github.com/user-attachments/assets/5387a167-01f9-4735-84a4-e051710ce7f6" />

• Restart Win10-Client when prompted, then sign in as CORP\Administrator to confirm domain login works.

<img width="1020" height="872" alt="image" src="https://github.com/user-attachments/assets/b5f3a491-8877-4607-915e-28d77d179142" />
<img width="272" height="151" alt="image" src="https://github.com/user-attachments/assets/ea4f3ca0-8202-4aca-a47e-e233eb6976dc" />

• Password: Your AD-DC Windows Server Administrator password
• Click OK.

<img width="344" height="181" alt="image" src="https://github.com/user-attachments/assets/16418e83-8213-4cbe-9755-a1fd89df1a0e" />
* Click OK on the "You must restart your computer to apply these changes" notice, click Close on System Properties, and click Restart Now.

3. Log In as a Domain User (max.lee):
	• Once WIN10-CLIENT reboots, click Other user at the bottom-left corner of the login screen.
	• Sign in as CORP\john.doe (or CORP\Administrator) using the password you set earlier!

<img width="1020" height="867" alt="image" src="https://github.com/user-attachments/assets/6c551657-99a8-4147-9880-36317bb3db51" />

4. Enable Windows Firewall on AD-DC:
	
	• Switch to AD-DC (Windows Server), open PowerShell as Administrator, and run:powershell
```
Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled True
```
<img width="980" height="261" alt="image" src="https://github.com/user-attachments/assets/da6451c9-7796-44cf-9624-0186ab43a05d" />

5. Verify WIN10-CLIENT Appears in Active Directory:
	• In Server Manager > Tools > Active Directory Users and Computers, click Computers under corp.local—you will see WIN10-CLIENT listed cleanly.

<img width="747" height="529" alt="image" src="https://github.com/user-attachments/assets/38d3d716-9ace-423a-95cf-45b30f87f4b2" />

---

Phase: Complete Your SOC Telemetry & Active Defense (Sysmon + CrowdSec)

---

### Install Sysmon on Both VMs (AD-DC & WIN10-CLIENT) Using the Browser (GUI)

Let's do these exact Installation inside AD-DC first, and then repeat the exact same 3 steps inside WIN10-CLIENT:

### Step 1: AD-DC

1. Download Sysmon in the VM's Browser:
	
	• Inside the VM, open Microsoft Edge (or Internet Explorer) and go to:
https://sysinternals.com

<img width="1901" height="857" alt="Screenshot 2026-11-24 123142" src="https://github.com/user-attachments/assets/f4b105b3-04d8-429c-a6ef-2ed0d3f3bab7" />

• Open Downloads, right-click Sysmon.zip > Extract All..., change the destination path to C:\Sysmon, and click Extract.

<img width="817" height="618" alt="Screenshot 2026-11-24 123912" src="https://github.com/user-attachments/assets/00f9bcd5-222e-46ea-9fb0-db5f85f78ad4" />

2. Download the SwiftOnSecurity Ruleset:

	• In the VM's browser, go to:
https://githubusercontent.com

<img width="1276" height="823" alt="image" src="https://github.com/user-attachments/assets/c9491377-ad53-499c-97d8-9671230dc9bd" />

• Press Ctrl + S, navigate to C:\Sysmon, make sure the file name is sysmonconfig-export.xml (and Save as type is All Files), and click Save.

<img width="614" height="463" alt="image" src="https://github.com/user-attachments/assets/9c690287-9384-4c1d-b1d6-36d50148a267" />

3. Register & Start the Sysmon Service (One Single Command):

• Inside the VM, open Command Prompt (or PowerShell) as Administrator and run:

```
C:\Sysmon\Sysmon64.exe -accepteula -i C:\Sysmon\sysmonconfig-export.xml
```
<img width="1267" height="819" alt="image" src="https://github.com/user-attachments/assets/bcb88cb8-7157-4111-a348-184fcce64222" />

* Refresh Services (F5)—you will immediately see Sysmon64 listed as Running!

### Step 2: Download Sysmon & the Ruleset in Microsoft Edge (WIN10-CLIENT)

1. Download Sysmon:
	
	• Open Microsoft Edge inside WIN10-CLIENT and navigate to:
https://sysinternals.com

2. Download the SwiftOnSecurity Ruleset:

	• Open a second tab in Edge and go to:
https://github.com
	
	• Click the green <> Code button > Download ZIP.

<img width="785" height="602" alt="Screenshot 2026-11-24 133105" src="https://github.com/user-attachments/assets/5808e6da-2714-4a52-9c10-c156459c6fab" />


3. Run This Single Command to Install & Start Sysmon on WIN10-CLIENT

* Click the Search bar at the bottom left, type cmd, right-click Command Prompt, and click Run as administrator (enter CORP\Administrator and your Domain Admin password when prompted).

* Paste and run:

```
C:\Sysmon\Sysmon64.exe -accepteula -i C:\Sysmon\sysmonconfig-export.xml
```

* Confirm you see Configuration file validated. and Sysmon64 started.!

<img width="1025" height="873" alt="Screenshot 2026-11-24 133454" src="https://github.com/user-attachments/assets/f0cf5ac9-7f4e-4332-8b60-7f3dd6e61022" />

<img width="1255" height="808" alt="image" src="https://github.com/user-attachments/assets/bacec4c6-f311-45da-92db-6e0ab8a10ae0" />

---

## Phase 5 — Live Attack Simulation & Auto-Ban Test
---

Now let's test our SOC detection and automated response pipeline end-to-end by simulating an SMB brute-force attack from WIN10-CLIENT against AD-DC:

1. Launch the Simulated Attack from WIN10-CLIENT:
	
	• Inside WIN10-CLIENT, open PowerShell (as john.doe) and run this loop to generate 6 rapid failed login attempts (Event ID 4625) against AD-DC:powershell

```
Add-Type -AssemblyName System.DirectoryServices.AccountManagement
$ctx = New-Object System.DirectoryServices.AccountManagement.PrincipalContext("Domain", "192.168.1.10")
1..10 | ForEach-Object { $ctx.ValidateCredentials("Administrator", "WrongPass$_") }

```


### Line-by-Line Breakdown

• Line 1: Add-Type -AssemblyName System.DirectoryServices.AccountManagement

	• Loads Windows' built-in Active Directory account management library into your PowerShell session.
	
	• This gives PowerShell direct access to domain authentication functions without needing extra tools or modules.

• Line 2: $ctx = New-Object System.DirectoryServices.AccountManagement.PrincipalContext("Domain", "192.168.1.10")

	• Creates a direct connection object (stored in the variable $ctx) targeting your Active Directory Domain at IP 192.168.1.10 (AD-DC).
	
	• Think of this as pointing the login prompt straight at your Domain Controller.

• Line 3: 1..10 | ForEach-Object { $ctx.ValidateCredentials("Administrator", "WrongPass$_") }

	• 1..10 | ForEach-Object { ... }: Repeats the code inside the curly braces 10 times in a rapid loop.
	
	• $ctx.ValidateCredentials(...): Asks the Domain Controller to verify a username and password pair (Administrator and WrongPass1, WrongPass2, up to WrongPass10).
	
	• Each failed check returns False on your screen and generates a genuine Windows Security Event ID 4625 (Failed Logon) on AD-DC, which overflows CrowdSec's 10-second leaky bucket (capacity: 5) almost instantly.

<img width="1025" height="472" alt="image" src="https://github.com/user-attachments/assets/044ca988-7b8a-4a5e-85d2-d5f8e5e6ed0a" />

2. Verify Detection & Auto-Ban on AD-DC:
	
• Switch to AD-DC, open Command Prompt (or PowerShell) as Administrator, and run:cmd

```
cscli alerts list
cscli decisions list
```

<img width="1273" height="391" alt="image" src="https://github.com/user-attachments/assets/1b18d051-fdfd-4eb8-a80d-a750ca189187" />

### Look at your screenshot on AD-DC:

• Alert ID 3 (created_at: 2026-11-30T09:20:26Z): CrowdSec detected the brand-new brute-force burst from Ip:192.168.1.101 (crowdsecurity/windows-bf) right after you lifted the previous ban.

• Decision ID 2402: Issued an active ban (expiration: 3h59m19s), blocking WIN10-CLIENT at the Windows Firewall layer within seconds.

• Confirm the Block: Try running ping 192.168.1.10 from WIN10-CLIENT—it will now time out because AD-DC's Windows Firewall bouncer actively dropped the attacker IP.

<img width="1054" height="207" alt="image" src="https://github.com/user-attachments/assets/d5526ba8-3b32-49f5-afeb-f7a96d740c92" />

• Unban Afterward: Run cscli decisions delete --ip 192.168.1.101 on AD-DC to restore normal access when you finish verifying.

 <img width="993" height="111" alt="image" src="https://github.com/user-attachments/assets/5bf7c6bc-6339-467f-97f3-82d380d38281" />

---

## Here Are Two Great Next Steps for My SOC Lab

1. SOC Analyst Triage (Inspect the Logs Behind the Alert):
	
• On AD-DC (Windows Security Log): Open Event Viewer (eventvwr.msc) > Windows Logs > Security and inspect Event ID 4625 (An account failed to log on) to see the source IP (192.168.1.101), target account (Administrator), and failure reason (0xC000006A — bad password).
	
<img width="1281" height="808" alt="image" src="https://github.com/user-attachments/assets/cea6b0a2-f0d4-47ca-800e-3cb071eb6a08" />

• On WIN10-CLIENT (Sysmon Operational Log): Open Event Viewer (eventvwr.msc) > Applications and Services Logs > Microsoft > Windows > Sysmon > Operational and inspect Event ID 1 (Process Create showing powershell.exe) and Event ID 3 (Network Connection showing powershell.exe connecting to 192.168.1.10:389 / 445).

<img width="1023" height="873" alt="image" src="https://github.com/user-attachments/assets/7041adee-5ce6-4319-9c32-f04674082102" />
<img width="1032" height="865" alt="image" src="https://github.com/user-attachments/assets/ae500cba-d812-4b4f-8d9a-8fd04aa48c32" />
	
• Restore Access Afterward: Run cscli decisions delete --ip 192.168.1.101 on AD-DC when you're ready to unban your workstation.

---
---

## Connect CrowdSec to the Free Web Console (Visual SOC Dashboard)
---

Right now, we view alerts and bans in PowerShell (cscli alerts list). Enrolling AD-DC in the free CrowdSec Console gives us a browser-based SOC dashboard with visual alert timelines, MITRE ATT&CK mapping, and IP reputation analytics without consuming extra RAM on your laptop.

1. Create a Free Account: On your host PC (or inside AD-DC), go to https://crowdsec.net and sign up for a free account.

<img width="1278" height="809" alt="image" src="https://github.com/user-attachments/assets/7184af6e-4477-40d6-b9a7-099ffac58499" />
<img width="1277" height="941" alt="image" src="https://github.com/user-attachments/assets/90606ea6-d210-40dc-9480-2e1d6ce5575d" />

### Exact Clicks on This Screen

	1. Question 1 (What activity domain do you work in?): Click Personal use (or Education / IT & Services).
	2. Question 2 (How big is your team?): Scroll down slightly and select Just me (or 1-5).
	3. Question 3: Select any primary goal (such as Testing / Home lab or Threat intelligence) and click Continue / Submit.

<img width="1269" height="933" alt="image" src="https://github.com/user-attachments/assets/018e31c8-153c-454a-ac27-02e3ec1005e5" />

* Get Your Command: Click Enroll an engine on the left sidebar—a panel will pop up showing your unique cscli console enroll <your-key> command with a Copy button.

<img width="1269" height="932" alt="image" src="https://github.com/user-attachments/assets/11fe6083-78db-4f87-890b-4735d2c52c70" />

1. Open PowerShell as Administrator on AD-DC.

2. Paste and run this exact enrollment command (without sudo):powershell

```cscli console enroll cmx5xu2by000302i3a40zowjp```

<img width="972" height="505" alt="image" src="https://github.com/user-attachments/assets/47fafb76-9fa5-47ac-aa2a-0ea3b477ebd9" />

Accept the Enrollment in Your Browser

* Switch back to the CrowdSec Console tab in Microsoft Edge (https://crowdsec.net).
* Close the popup (X) and refresh the page (F5).
* Click Accept on the new Security Engine (WIN-HLFTB63T3VI) prompt that appears at the top of the page.


<img width="1265" height="936" alt="image" src="https://github.com/user-attachments/assets/618bb6e8-2cc5-4f17-9c74-ee193a7f292e" />

<img width="1270" height="933" alt="image" src="https://github.com/user-attachments/assets/873231d0-c503-4dad-b087-2d4803e1b099" />

3. Restart the CrowdSec service so it syncs with the web console:powershell

```Restart-Service CrowdSec```


<img width="973" height="507" alt="image" src="https://github.com/user-attachments/assets/fb78981e-be7c-4a8f-bb1b-a428a63f1c58" />

4. Approve on the Dashboard:

* Switch back to your browser and refresh the page (F5)—you will see WIN-HLFTB63T3VI show a green Online status along with your attached windows-firewall-bouncer.

<img width="1268" height="934" alt="image" src="https://github.com/user-attachments/assets/29bc0372-79a8-486e-8224-f89b8c6871fd" />


### What My Screenshot Confirms

• Engine Online: WIN-HLFTB63T3VI appears under active Engines with the Windows icon and green online status indicator.

• Active Defenses Synced: The card confirms 50 Scenarios loaded (crowdsecurity/windows), 1 Remed. active (cs-windows-firewall-bouncer), and 1 Blocklists subscribed (CrowdSec Community Threat Intelligence).

• Onboarding Progress: Notice Enroll an engine is now checked off (1/4 in the Getting Started checklist).

---
---

# Centralized Detection & Automated Containment (CrowdSec SOAR)
---
## 1. Watch a Live Attack Appear on Your Web Dashboard
---

Right now **ALERTS 24H** shows 0 because the console only displays alerts generated after enrollment. Let's run one quick brute-force simulation from WIN10-CLIENT so you can watch a live alert and ban appear in Alerts Explorer and Decisions:

1. Ensure 192.168.1.101 Is Unbanned on AD-DC:

In AD-DC's PowerShell window, run:powershell

```cscli decisions delete --ip 192.168.1.101``


<img width="979" height="504" alt="image" src="https://github.com/user-attachments/assets/fdd191b3-1e6a-42ec-8dcb-a4761bfba125" />

2. Trigger the Fast .NET Brute-Force Burst on WIN10-CLIENT:

```
Add-Type -AssemblyName System.DirectoryServices.AccountManagement
$ctx = New-Object System.DirectoryServices.AccountManagement.PrincipalContext("Domain", "192.168.1.10")
1..10 | ForEach-Object { $ctx.ValidateCredentials("Administrator", "WrongPass$_") }
```

<img width="1031" height="288" alt="image" src="https://github.com/user-attachments/assets/905a8291-a525-4643-acd5-98838c0ddf68" />

3. Inspect the Live Alert on Your Web Dashboard:

Switch back to your browser on app.crowdsec.net, refresh (F5), <img width="1261" height="930" alt="image" src="https://github.com/user-attachments/assets/9e04b2a3-9c17-4af9-a96b-307e9bca405a" />
 and click Alerts Explorer or Decisions on the left sidebar—you will see your live brute-force detection, source IP (192.168.1.101), MITRE ATT&CK tag (T1110), and active Windows Firewall ban!


<img width="1278" height="930" alt="image" src="https://github.com/user-attachments/assets/f6b9e11f-0124-4eae-a041-d36a80cd5e3b" />


What My Dashboard Screenshot Validates

• Live Alert Ingestion: Alerts Explorer shows 1 live alert from your enrolled Domain Controller (Engine: WIN-HLFTB63T3VI).

• Attacker & Scenario Identification: CrowdSec flagged Source: 192.168.1.101 (WIN10-CLIENT) under crowdsecurity/windows-bf (1 alert over <1m).

• Automated Remediation: The 1 decision badge confirms the active Windows Firewall ban was pushed and synced to the cloud console, automatically checking off Analyze your first alerts (2/4) in your Getting Started checklist.

---

## Steps to Complete Your SOC Lab

1. Inspect the Decision & Restore Access:
	
• Click Decisions on the left sidebar (just behind the Getting Started box) to view your active ban rule visually.

<img width="1270" height="935" alt="image" src="https://github.com/user-attachments/assets/426f3905-7eb1-4969-be9e-e1bd5b25461c" />

• Run cscli decisions delete --ip 192.168.1.101 in your AD-DC PowerShell window when you are ready to unban WIN10-CLIENT.

<img width="698" height="71" alt="image" src="https://github.com/user-attachments/assets/03b80a68-2f2e-45f1-86dd-b946e4dff487" />

---



2. Proceed to Option 2 (MITRE ATT&CK Sysmon Triage) or Option 3 (Portfolio Wrap-Up):

	• Run harmless Encoded PowerShell (T1059.001) and AD Enumeration (T1135) simulations on WIN10-CLIENT to analyze process trees in Sysmon Event Viewer, or lock in final VirtualBox snapshots and document your project.

---

## 2. Endpoint Threat Hunting & Log Forensics with Sysmon 

Let's generate real MITRE ATT&CK telemetry on WIN10-CLIENT and inspect the forensic artifacts in Event Viewer for my GitHub portfolio.

### Ensure WIN10-CLIENT Is Unbanned on AD-DC

1. Switch to your AD-DC Administrator PowerShell window.

2. Run this command to lift the firewall ban from your earlier test so WIN10-CLIENT can query Active Directory cleanly:powershell

```cscli decisions delete --ip 192.168.1.101```

### Run Two MITRE ATT&CK Post-Exploitation Simulations on WIN10-CLIENT

1. Switch to WIN10-CLIENT (logged in as CORP\max.lee) and open PowerShell.

2. Run these two harmless red-team simulation commands one by one:

---

• Simulation A — Obfuscated PowerShell Execution (MITRE ATT&CK T1059.001):powershell

```powershell.exe -EncodedCommand dwBoAG8AYQBtAGkA```

<img width="1021" height="171" alt="image" src="https://github.com/user-attachments/assets/2019d32b-4dc0-4f6d-94d3-59d8a59fce90" />

(This command executed a Base64-encoded PowerShell payload (dwBoAG8AYQBtAGkA, which decodes to whoami), confirming your elevated corp\administrator session while generating a high-signal MITRE ATT&CK T1059.001 event for Sysmon.).

---

• Simulation B — Active Directory Domain Controller Discovery (MITRE ATT&CK T1018):powershell

```nltest /dclist:corp.local```

<img width="1023" height="311" alt="image" src="https://github.com/user-attachments/assets/42f046cc-e0e9-4a80-95f5-3ad56e025161" />

(Simulates an attacker enumerated Primary Domain Controller (WIN-HLFTB63T3VI.corp.local [PDC]), completing both MITRE ATT&CK post-exploitation simulations (T1059.001 and T1018) on Win10-Client!).

---

### 3: Hunt & Capture the Forensic Proof in Sysmon Event Viewer

1. Still on WIN10-CLIENT, click the Search bar at the bottom left, type eventvwr, right-click Event Viewer, and click Run as administrator (authenticate with CORP\Administrator and your Domain Admin password).

<img width="450" height="475" alt="image" src="https://github.com/user-attachments/assets/db35e081-c626-4939-90d1-0d1c93d65311" />

2. In the left sidebar, navigate to:
Applications and Services Logs > Microsoft > Windows > Sysmon > Operational

3. Look at the top Event ID 1 (Process Create) entries and click each one to inspect the General tab details at the bottom:

• Artifact 1: Shows Image: C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe with CommandLine: powershell.exe -EncodedCommand dwBoAG8AYQBtAGkA and User: CORP\max.lee.

<img width="1018" height="875" alt="image" src="https://github.com/user-attachments/assets/0ba65ffd-53b9-4d64-8d9e-d284678700d5" />


• Artifact 2: Shows Image: C:\Windows\System32\nltest.exe with CommandLine: nltest /dclist:corp.local and ParentImage: ...powershell.exe.

<img width="1019" height="864" alt="image" src="https://github.com/user-attachments/assets/2ce04fd5-1e07-40cf-acd2-14ddc7137dbb" />



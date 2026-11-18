# Enterprise-SOC-Home-Lab

## This project documents the architecture, deployment, and testing of a simulated enterprise Security Operations Center (SOC) home lab. Designed to replicate a small corporate Windows network, this environment demonstrates how to segment network traffic, collect deep endpoint telemetry, and automate threat mitigation against common cyberattacks.

## Core Lab Stack:

• Network Security & Routing: pfSense Firewall (WAN/LAN isolation)

• Identity & Access Management: Windows Server Active Directory Domain Services (AD DS)

• Endpoint Simulation: Domain-joined Windows 10/11 Workstation

• Endpoint Telemetry: Microsoft Sysmon (configured with community threat-hunting rules)

• Detection & Response: CrowdSec IPS & Windows Firewall Bouncer


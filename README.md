## Course 1: Introduction to Cybersecurity

# Lab 1: Phishing Email Threat Analysis

# 📌 Objective
The goal of this lab was to analyze a suspicious customer email, identify specific indicators of phishing, and isolate potential threat vectors.

# 🛠️ Tools & Technologies Used
* **Visual Threat Inspection:** Used to analyze structural anomalies in layouts and brand elements.
* **Email Domain Validation:** Used to inspect sender source integrity and embedded hyperlink security.

# 📝 Step-by-Step Methodology

### Step 1: Analyzing Sender Credentials
I inspected the sender metadata and discovered a massive technical anomaly. The display name used a typo ("POLLO"), and the source email address contained a double symbol syntax error ('service@@polo.com').

### Step 2: Evaluating Visual Graphics
I analyzed the corporate branding assets within the email body. The embedded blue square logo graphic contained a misspelled corporate name ('@pollo' instead of '@apollo'), confirming a low-quality visual replication attempt by an attacker.

<img width="1222" height="1030" alt="Screenshot 2026-08-31 122436" src="https://github.com/user-attachments/assets/36b35599-74d6-4ec0-ae5e-f7112eb093ae" />

### Step 3: Checking Link and Text Authenticity
I evaluated the message phrasing and embedded call-to-action hyperlink. The text used urgent, grammatically broken English, and the link pointed to a non-secure 'http://' domain on a generic third-party web form ('123contactform.com') rather than an official corporate server.

## 🛡️ Remediation & Key Takeaways
To protect a corporate infrastructure from this threat vector, I would recommend:
1. Implementing email authentication protocols like **SPF, DKIM, and DMARC** to filter out spoofed external domains.
2. Flagging and blocking the malicious link endpoint at the corporate secure email gateway level.
3. Conducting organization-wide security awareness training regarding phishing urgency indicators.
4. Conducting organization-wide security awareness training regarding phishing urgency indicators.
Use code with caution.Once you update your GitHub README text with this layout, let me know:Do you want to add the screenshot of the phishing quiz to your repository?Are you ready to dive into the next section of Chapter 1?Try without personalization

# Lab 2: Real-World Breach Tracker

| **Incident Date** | **Affected Organization** | **What Was Taken?** | **What Exploits Were Used?** | **How to Prevent This Security Breach?** | **Reference Source** |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Sept 8, 2023 | **MGM Resorts International** | Guest names, phone numbers, dates of birth, and government ID numbers. | **Vishing & Social Engineering:** Attackers used LinkedIn data to impersonate an employee and tricked the IT helpdesk into resetting account access. | Enforce strict identity verification checks at the IT helpdesk and use phishing-resistant Multi-Factor Authentication (MFA). | [Netwrix Forensic Report](https://netwrix.com/en/resources/blog/mgm-cyber-attack/) |
| April 14, 2024 | **AT&T** | Call and text message metadata logs of nearly all cellular customers. | **Third-Party Cloud Compromise:** Hackers used stolen credentials to access an unprotected AT&T storage workspace on a cloud data platform. | Enforce mandatory Multi-Factor Authentication (MFA) across all third-party integrations and cloud environments. | [Panorays Technical Breakdown](https://panorays.com/blog/att-data-breach-what-happened/) |
| Feb 21, 2024 | **Change Healthcare** | 6 Terabytes of sensitive patient medical histories, billing details, and insurance records. | **Compromised Perimeter Gateway:** Threat actors used leaked credentials to log directly into a Citrix remote-access portal that lacked MFA. | Require strict Multi-Factor Authentication (MFA) on all internet-facing employee portals and remote-access VPN endpoints. | [Hyperproof Security Case Study](https://hyperproof.io/resource/understanding-the-change-healthcare-breach/)  |
| Jan 12, 2024 | **Microsoft (Midnight Blizzard)** | Corporate executive emails, attachments, and internal cryptographic source keys. | **Password Spraying Attack:** Threat actors systematically guessed common passwords on an unmonitored legacy corporate test account lacking MFA. | Implement automated credential rotation policies, monitor for anomalies via legacy sandboxes, and mandate universal MFA. | [Microsoft Security Insights](https://www.microsoft.com/en-us/security/blog/2024/01/25/midnight-blizzard-guidance-for-responders-on-nation-state-attack/) |
| May 31, 2023 | **Progress MOVEit Transfer** | Personal and financial records belonging to over 2,700 organizations worldwide. | **Zero-Day SQL Injection (CVE-2023-34362):** Attackers exploited a critical code vulnerability in a file-transfer web app to deploy a malicious web shell. | Execute regular static/dynamic code analysis audits, implement strict application input validation, and deploy patches rapidly. | [SentinelOne Code Report](https://www.sentinelone.com/blog/cve-2023-34362-moveit-transfer-vulnerability/) |

---

## Course 2: Networking Basics

# Lab 3: Configure & Secure a Home Wireless Network (Cisco Packet Tracer)

### Objective
Build, configure, and harden a multi-room home/SOHO network in **Cisco Packet Tracer** by establishing physical WAN/LAN cabling, securing wireless communications, and verifying end-to-end DHCP and IPv4 connectivity across wired and wireless clients.

### Network Architecture & Tasks Completed
* **Physical Cabling (Layer 1):** Connected the **Coaxial Splitter** to the **Cable Modem** and **TV** using **coaxial cables**, linked the **Cable Modem** to the **Home Wireless Router's Internet (WAN)** port, and connected the **Office PC** (`GigabitEthernet 1`) and **Bedroom PC** (`GigabitEthernet 2`) to the router's **LAN** ports using Ethernet straight-through cables.
* **Router Hardening & DHCP Restriction:** Accessed the wireless router's web management GUI, replaced the default administrator password, and restricted the **DHCP server IPv4 address pool** by configuring a **maximum user limit (`Max User`)** to prevent unauthorized IP exhaustion.
* **Wireless Security Configuration (2.4 GHz):** Replaced the default router **SSID** with a custom network name (avoiding brand/model disclosure) and enabled **WPA2-Personal (AES)** authentication and encryption with a secure **passphrase**.
* **Client Onboarding & Verification:** Enabled **DHCP client** IPv4 addressing on both the **Office PC** and **Bedroom PC**, connected the **Laptop** wirelessly (`Wireless 1`) using the custom SSID and passphrase, and verified full network connectivity with **100% lab completion (`19/19` score across IP, Physical, and Configuration items)**.
  
  <img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/72f6c042-c7e0-4e73-acb4-8e47431eb3c2" />


  <img width="1920" height="847" alt="image" src="https://github.com/user-attachments/assets/c77484e1-0d69-479e-a89d-69efdd9f2af4" />


  <img width="1920" height="352" alt="image" src="https://github.com/user-attachments/assets/6399d2e4-dde7-4efa-a2f6-7bad3d5792b0" />


### Key Security Takeaways
* Separating internal **LAN** ports from the external **Internet (WAN)** port ensures the router's built-in NAT and firewall properly isolate internal home devices from the public internet.
* Replacing default router admin credentials, changing the default SSID, limiting maximum DHCP users, and enabling **WPA2-Personal** encryption with a strong passphrase prevents unauthorized configuration changes, rogue IP assignments, and wireless packet sniffing.

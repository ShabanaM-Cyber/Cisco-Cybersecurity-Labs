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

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

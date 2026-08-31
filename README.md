# Lab Name: [Insert Name, e.g., Analyzing a Simulated Malware Attack]

# 📌 Objective
The goal of this lab was to inspect a captured network traffic file (.pcap) to identify anomalous activity, pinpoint the infected host machine, and determine the source of the malicious payload.

# 🛠️ Tools & Technologies Used
* **Wireshark:** Used for deep packet inspection and network traffic analysis.
* **Cisco Packet Tracer:** (Delete if not used) Used to simulate enterprise firewall environments.
* **Linux Command Line:** Used to check network configurations.

# 📝 Step-by-Step Methodology

### Step 1: Initial Traffic Analysis
I opened the capture file in Wireshark and filtered the traffic using `http.request.method == "POST"` to look for outbound data transfers. I noticed an unusual volume of traffic communicating with an unrecognized external IP address (`192.168.1.105`).

### Step 2: Isolating the Compromised Machine
By checking the source MAC and IP addresses inside the suspicious TCP streams, I isolated the exact local machine initiating the requests. 

*[Place your first screenshot showing Wireshark traffic logs right here!]*

### Step 3: Determining the Threat Vector
I followed the TCP stream of the suspicious conversation and discovered an unencrypted download of an executable file (`payload.exe`). 

*[Place your second screenshot showing the isolated payload info here!]*

## 🛡️ Remediation & Key Takeaways
To fix this vulnerability in a live production environment, I would:
1. Isolate the infected workstation immediately from the local VLAN network to stop lateral spread.
2. Implement an Access Control List (ACL) rule on the enterprise firewall to explicitly block the malicious destination IP.

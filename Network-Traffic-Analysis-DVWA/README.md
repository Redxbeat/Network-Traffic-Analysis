Network Traffic Analysis using Wireshark, tcpdump & DVWA
📌 Objective
To capture and analyze network traffic in a controlled Docker-based lab environment to identify HTTP communication patterns and detect potential web vulnerabilities.
🛠 Tools Used
Kali Linux
Docker
DVWA (Damn Vulnerable Web Application)
tcpdump
Wireshark
🧪 Lab Setup
DVWA deployed inside Docker container
Docker bridge network used for traffic capture
tcpdump used to capture packets
Wireshark used for protocol analysis

📡 Packet Capture

Traffic captured between:
Client: 172.18.0.2
Server: 172.18.0.1
Port: 80 (HTTP)
🔎 Traffic Analysis
Identified HTTP GET requests
Analyzed TCP handshake
Followed HTTP Stream
Observed server fingerprint: Apache/2.4.25 (Debian)
Detected session cookies (PHPSESSID)
Verified insecure HTTP communication
⚠ Security Observations
Application runs over HTTP (unencrypted)
Session ID exposed in clear text
Security level set to LOW
Vulnerable endpoints identified


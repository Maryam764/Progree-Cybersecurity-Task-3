# Progree-Cybersecurity-Task-3
# Task 3: Wireshark Packet Analysis

## Progree Cybersecurity Internship

### Project Overview
This project focuses on practical network traffic analysis using **Wireshark** and **TShark** in an isolated virtual lab environment. The objective was to inspect network packets, understand communication protocols, analyze TCP connections, and identify security risks associated with unencrypted network traffic.

### Objectives
- Capture and analyze network traffic using Wireshark.
- Examine the TCP three-way handshake.
- Inspect packet layers and HTTP request/response traffic.
- Analyze FTP authentication and file-transfer traffic.
- Understand potential indicators of unauthorized data transfer.
- Identify network security weaknesses and recommend mitigations.

### Lab Environment

| Component | Configuration |
|---|---|
| Analysis machine | Kali Linux |
| Target machine | Metasploitable 2 |
| Packet analyzer | Wireshark 4.6.4 |
| CLI analyzer | TShark 4.6.10 |
| Kali IP | 192.168.56.10 |
| Target IP | 192.168.56.20 |
| Network | Isolated VirtualBox Internal Network |

### Practical Work Performed

**1. ICMP Traffic Analysis**
- Captured ICMP packets to verify network connectivity.
- Examined ARP traffic associated with local communication.

**2. TCP Three-Way Handshake**
- Analyzed SYN, SYN-ACK, and ACK packets.
- Examined TCP connection establishment.

**3. HTTP Traffic Analysis**
- Captured an HTTP HEAD request and server response.
- Identified the HTTP 200 OK status.
- Examined server response headers and software information.

**4. FTP Traffic Analysis**
- Inspected FTP authentication and control-channel traffic.
- Observed the security risk of plaintext credentials.
- Analyzed passive-mode FTP communication.

**5. FTP File Transfer**
- Performed a controlled upload of a benign 48-byte test file.
- Identified the separate FTP data channel.
- Examined TCP conversation statistics.

**6. Traffic and Exfiltration Indicators**
- Studied traffic direction, transfer volume, destination ports, and file-transfer commands.
- Discussed indicators that could help identify suspicious outbound transfers.

### Key Findings
- The TCP three-way handshake was successfully identified.
- HTTP communication returned a successful 200 OK response.
- FTP authentication information was visible in plaintext.
- Passive-mode FTP used a separate data connection on TCP port 65148.
- A controlled 48-byte test-file upload was successfully completed.
- The exercise demonstrated potential exfiltration indicators but did not establish actual malicious data exfiltration.

### Security Recommendations
- Replace unencrypted FTP with SFTP or FTPS.
- Use encrypted protocols for sensitive communications.
- Monitor unusual outbound traffic and unexpected destinations.
- Investigate abnormal transfer volumes and repeated uploads.
- Restrict unnecessary network services.
- Correlate packet analysis with endpoint and network security logs.

### Repository Contents
- `Task3_Wireshark_Packet_Analysis_Report.docx` — Final practical report.
- `screenshots/` — Sanitized screenshots documenting packet analysis.
- `README.md` — Project overview and documentation.

### Security Notice
Raw FTP captures and screenshots containing plaintext authentication information are intentionally excluded from this public repository. Only sanitized evidence should be shared.

### Conclusion
This project provided practical experience in packet inspection, TCP analysis, HTTP and FTP protocol investigation, and identifying network security risks. It demonstrated the importance of encryption and network traffic monitoring in protecting data confidentiality.

**Tools:** Kali Linux | Wireshark | TShark | VirtualBox

**Internship:** Progree Cybersecurity Internship

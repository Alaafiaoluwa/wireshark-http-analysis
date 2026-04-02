# Wireshark HTTP Analysis
Analysis of HTTP GET and POST requests using Wireshark, including packet capture, filtering, and security insights.

## 📌 Project Overview
This project focuses on analyzing HTTP GET and POST requests using Wireshark. The goal is to understand how web traffic flows across a network and identify potential security insights from captured packets.

---

## 🎯 Objective
- Capture live network traffic
- Filter HTTP requests
- Identify GET and POST methods
- Analyze packet details for security insights

---

## 🛠️ Tools Used
- Wireshark
- Web Browser

---

## 🧪 Methodology
1. Launched Wireshark and selected the active network interface
2. Started packet capture
3. Visited the test website: http://testasp.vulnweb.com/
4. Applied HTTP filter:
   ```
   http
   ```
5. Identified GET and POST requests
6. Analyzed packet details

---

## 🔍 Findings
- Successfully captured HTTP traffic
- Identified multiple GET requests
- Observed POST request data being transmitted
- Noted that HTTP traffic is not encrypted

---

## ⚠️ Security Insight
HTTP traffic is not secure because data is transmitted in plain text. This makes it vulnerable to interception and attacks such as packet sniffing.

---

## 📸 Screenshots
(Add your Wireshark screenshots here)

---

## ✅ Conclusion
This project helped me understand how network traffic can be analyzed using Wireshark and highlighted the importance of secure communication protocols like HTTPS.

---

## 📚 Skills Gained
- Network Traffic Analysis  
- Packet Filtering  
- Understanding HTTP Protocol  
- Basic Security Analysis  

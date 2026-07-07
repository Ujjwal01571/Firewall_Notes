# 🔥 Firewall

## 📌 What is a Firewall?

A **Firewall** is a network security system that monitors and controls incoming and outgoing network traffic based on predefined security rules. It acts as a **barrier between a trusted internal network and untrusted external networks (such as the Internet)** to prevent unauthorized access and cyber threats.

---

## 🎯 Purpose of a Firewall

- Block unauthorized access
- Allow legitimate network traffic
- Protect systems from hackers and malware
- Monitor network activity
- Enforce security policies

---

## ⚙️ How a Firewall Works

1. A device sends or receives network traffic.
2. The firewall inspects each packet.
3. It compares the traffic against predefined rules.
4. The firewall either:
   - ✅ Allows the traffic
   - ❌ Blocks the traffic
5. Logs the activity for monitoring and analysis.

---

## 🛡️ Types of Firewalls

### 1. Packet Filtering Firewall
- Inspects individual packets.
- Filters traffic using IP addresses, ports, and protocols.
- Fast but provides limited security.

### 2. Stateful Inspection Firewall
- Tracks active network connections.
- Makes decisions based on connection state.
- More secure than packet filtering.

### 3. Proxy Firewall
- Acts as an intermediary between clients and servers.
- Hides internal network details.
- Provides strong security.

### 4. Next-Generation Firewall (NGFW)
- Includes traditional firewall features plus:
  - Deep Packet Inspection (DPI)
  - Intrusion Prevention System (IPS)
  - Malware protection
  - Application awareness
  - SSL inspection

### 5. Web Application Firewall (WAF)
- Protects web applications from attacks such as:
  - SQL Injection
  - Cross-Site Scripting (XSS)
  - Cross-Site Request Forgery (CSRF)

---

## 📊 Firewall Deployment Types

### Hardware Firewall
- Installed as a physical appliance.
- Protects an entire network.

### Software Firewall
- Installed on individual computers.
- Protects a single device.

### Cloud Firewall
- Security delivered through cloud services.
- Ideal for cloud-based infrastructure.

---

## ✅ Advantages

- Prevents unauthorized access
- Blocks malicious traffic
- Reduces cyber attacks
- Monitors network activity
- Protects sensitive information
- Enforces organizational security policies

---

## ❌ Limitations

- Cannot stop attacks already inside the network
- Misconfigured rules can create security risks
- May impact network performance
- Cannot protect against social engineering attacks

---

## 🔍 Common Firewall Rules

| Rule | Action |
|------|--------|
| Allow HTTP (Port 80) | ✅ Allow |
| Allow HTTPS (Port 443) | ✅ Allow |
| Allow SSH (Port 22) | Restricted |
| Block Telnet (Port 23) | ❌ Block |
| Allow DNS (Port 53) | ✅ Allow |

---

## 🌍 Real-World Example

A company firewall:
- Allows employees to browse websites over HTTPS.
- Blocks malicious IP addresses.
- Prevents unauthorized remote access.
- Logs suspicious activities for security analysis.

---

## 📚 Common Firewall Solutions

- Windows Defender Firewall
- pfSense
- Cisco ASA
- Fortinet FortiGate
- Palo Alto Networks Firewall
- Check Point Firewall
- Sophos Firewall

---

## 🔑 Key Takeaways

- A firewall is the first line of defense in network security.
- It filters network traffic based on predefined security rules.
- Firewalls can be hardware, software, cloud-based, or next-generation.
- Proper firewall configuration is essential for protecting systems from cyber threats.

---

## 📖 Interview Questions

### Q1. What is a firewall?
A firewall is a security device or software that filters incoming and outgoing network traffic based on predefined rules.

### Q2. What is the difference between a hardware and software firewall?
- Hardware Firewall protects the entire network.
- Software Firewall protects individual devices.

### Q3. What is Stateful Inspection?
It tracks active connections and makes filtering decisions based on the connection state.

### Q4. What is a Next-Generation Firewall (NGFW)?
An advanced firewall that includes DPI, IPS, application control, malware protection, and SSL inspection.

### Q5. Why is a firewall important?
It protects systems by preventing unauthorized access, blocking malicious traffic, and enforcing network security policies.

---

**Author:** Ujjwal Kumar  
**Topic:** Cyber Security | Networking | Firewall

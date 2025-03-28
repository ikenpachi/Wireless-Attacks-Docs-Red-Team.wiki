
# Kismet – Complete Guide

## Introduction  
**Kismet** is a powerful wireless network detector, sniffer, and intrusion detection system. It allows you to capture and analyze wireless packets from networks, detect hidden networks, and monitor wireless traffic in real-time.

---

## Installation  

### Linux (Debian/Ubuntu)  
```bash
sudo apt update && sudo apt install kismet -y
```

### macOS (Homebrew)  
```bash
brew install kismet
```

### Windows  
Windows installation can be done via **Cygwin**, but it is not officially supported.  

---

## Main Features  

### 1. Network Detection  
Kismet can detect and list nearby wireless networks, even those that are hidden (non-broadcast SSID networks).  
```bash
kismet
```
Explanation: Launches Kismet’s interactive interface to start monitoring networks.

### 2. Packet Sniffing  
Kismet captures packets from all networks it detects. You can save these packets for later analysis.  
```bash
kismet -t capturefile.pcap
```
Explanation: Saves the captured data to a `.pcap` file, which can be analyzed using tools like **Wireshark**.

### 3. WEP and WPA Cracking Integration  
Kismet can work with **Aircrack-ng** and other tools to perform WEP/WPA cracking. It helps in capturing the necessary packets for further analysis.

### 4. Signal and Client Monitoring  
You can monitor the signal strength, channel usage, and connected clients for each network detected.  
```bash
kismet -c wlan0mon
```
Explanation: `-c` specifies the wireless interface in monitor mode.

### 5. Intrusion Detection  
Kismet can detect certain types of network attacks, such as **deauthentication attacks** or unauthorized access points. It will alert you to any unusual activity.

---
---

## References  
- [Official Website](https://kismetwireless.net/)  
- [Project GitHub](https://github.com/kismetwireless/kismet)

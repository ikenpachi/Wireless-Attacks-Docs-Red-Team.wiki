# 📌 1. Introduction

Wireless networks are essential for modern communication, but they also represent a major attack vector. This documentation explores the main vulnerabilities in Wi-Fi networks and how to test them in a **Red Team** context.

**⚠ Legal Disclaimer: All content here is intended for educational purposes and testing in controlled environments. Misuse may violate laws and local regulations.**

---

# 📖 2. Basic Concepts

Before diving into attacks, it's essential to understand the fundamentals of wireless networks.

### 🔹 **What is a Wi-Fi network?**
Wi-Fi (**Wireless Fidelity**) is a wireless communication technology based on the **IEEE 802.11** standard. It operates on different frequencies (**2.4GHz, 5GHz, and 6GHz**) and can be secured using protocols such as **WEP, WPA, WPA2, and WPA3**.

### 🔹 **Key elements of a Wi-Fi network**
- **SSID (Service Set Identifier)** – The name of the Wi-Fi network.
- **BSSID (Basic Service Set Identifier)** – The MAC address of the access point (AP).
- **Monitor Mode** – Allows you to capture Wi-Fi packets without connecting to a network.
- **Handshakes** – The authentication process in WPA/WPA2 networks.

### 🔹 **Main vulnerabilities**
- **Open networks** – Unencrypted traffic.
- **WPA2 password cracking** – Exploiting captured handshakes.
- **Evil Twin attacks** – Creating fake access points.
- **Deauthentication attacks** – Forcing devices to disconnect.

# Bettercap – Comprehensive Network Attack Tool

## Introduction
**Bettercap** is a powerful tool for network security assessments, supporting **Wi-Fi attacks, network monitoring, Man-in-the-Middle (MITM) attacks, deauthentication, and credential sniffing**. It is an advanced alternative to traditional tools like Ettercap.

---

## Installation

### Linux (Debian/Ubuntu/Kali)
```bash
sudo apt update && sudo apt install bettercap -y
```

### Arch Linux
```bash
sudo pacman -S bettercap
```

### Manual Installation (Latest Version)
```bash
sudo gem install bettercap
```

---

## Usage

### Start Bettercap Interactive Mode
```bash
sudo bettercap
```

### Wi-Fi Sniffing and Attack Mode
```bash
sudo bettercap -caplet wifi
```

**Explanation:**  
- Enables **Wi-Fi monitoring** and **automated attack modes**.

### Deauthenticating Clients
```bash
wifi.deauth XX:XX:XX:XX:XX:XX
```

**Explanation:**  
- Disconnects all clients from a Wi-Fi network.

---

## References  
- [Official Bettercap GitHub](https://github.com/bettercap/bettercap)  


# Macchanger – MAC Address Spoofing Tool

## Introduction
**Macchanger** allows users to change the **MAC address** of their network interface, useful for **anonymity, bypassing MAC filtering, and testing network security**.

---

## Installation

### Linux (Debian/Ubuntu/Kali)
```bash
sudo apt update && sudo apt install macchanger -y
```

---

## Usage

### Display Current MAC Address
```bash
macchanger -s wlan0
```

### Set a Random MAC Address
```bash
sudo macchanger -r wlan0
```

### Restore Original MAC Address
```bash
sudo macchanger -p wlan0
```

---

## References  
- [Macchanger Documentation](https://www.kali.org/tools/macchanger/)  

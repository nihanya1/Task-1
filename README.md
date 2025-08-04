# Cyber Security Internship - Task 1: Local Network Port Scan

## 🎯 Objective
To identify active devices on the local network and detect open TCP ports using Nmap.

## 🧰 Tools Used
- Nmap 7.97 (TCP SYN Scan)
- Windows 10 Command Line

## 🛰️ Network Details
- Local Network Range: 192.168.1.0/24
- Total Hosts Up: 9

## 📊 Port Scan Summary
See `port_analysis_table.md` for full details of open ports, services, and device vendors.

## 🔐 Risk Analysis
- **Port 23 (Telnet)** found on 192.168.1.1 is outdated and insecure.
- **Port 445/139/135** on 192.168.1.131 exposes Windows file sharing services.
- **UPnP (1900)** may expose local devices to external control without user interaction.

## 💾 Output
Nmap scan results saved in `scan_results.txt`.



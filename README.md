# Cybersecurity-Home-Lab

## Overview

This repository documents my personal cybersecurity home lab, where I explore networking, Linux administration, and security concepts through hands-on experimentation. The lab serves as a practical environment for reinforcing concepts learned through coursework, technical books, and independent study.

My goal is to understand how systems work, how common attacks occur, and how security controls can be used to detect and prevent them.

> **Disclaimer:** All testing is performed in isolated virtual machines or on personally owned hardware within a controlled lab environment. Nothing in this repository is intended for use against systems without explicit authorization.

---

## Lab Environment

### Hardware

* Raspberry Pi
* USB Wi-Fi Adapter
* Personal laptop

### Operating Systems

* Kali Linux
* Ubuntu Linux
* Windows (Virtual Machines)

### Virtualization

* VirtualBox 
* VMWare
* UTM (Apple)

---

## Technologies & Tools

### Operating Systems

* Linux command line
* Bash
* SSH
* Package management
* File permissions
* User and group management

### Networking

* TCP/IP
* Ethernet
* ARP
* DNS
* DHCP
* HTTP/HTTPS
* ICMP
* SSH

### Security Tools

* Wireshark
* tcpdump
* Python
* Git

---

## Topics Studied

* Linux system administration
* Network protocol analysis
* Packet capture and inspection
* Identity and access concepts
* Authentication vs. authorization
* Principle of Least Privilege
* Role-Based Access Control (RBAC)
* Network troubleshooting
* Security monitoring fundamentals
* Defensive security concepts
* Ethical hacking fundamentals

---

## Certifications & Structured Study

* Studied materials aligned with **Google Cybersecurity Certificate** curriculum
* Studied core concepts covered in **CompTIA Security+ (SY0-701)** including:

  * Threats, vulnerabilities, and attacks
  * Identity and access management (IAM)
  * Cryptography fundamentals
  * Risk management and compliance concepts
* Studied networking fundamentals aligned with **CompTIA Network+**
* Currently studying topics aligned with **Cisco CCNA**, including:

  * Routing and switching fundamentals
  * IP addressing and subnetting
  * Network device configuration concepts
  * Network troubleshooting and protocols

---

## Projects

### ARP Security Lab

Python-based utilities created to better understand Layer 2 networking and common attack techniques.

Current components include:

* **ARP Detector**

  * Detects potential ARP spoofing activity by monitoring IP-to-MAC address changes.

* **ARP Spoofer**

  * Demonstrates how ARP poisoning works in a controlled lab environment to better understand man-in-the-middle attacks.

* **CAM Table Flooder**

  * Explores switch CAM table behavior and illustrates why modern network security features such as port security are important.

---

### Network Traffic Analysis

Used Wireshark and tcpdump to analyze network traffic, including:

* TCP handshakes
* ARP requests and replies
* DNS lookups
* DHCP exchanges
* HTTP/HTTPS communication
* ICMP traffic

The objective is to better understand how devices communicate and how abnormal behavior can be identified through packet analysis.

---

### Linux Administration

Hands-on practice with Linux including:

* Navigating the filesystem
* Managing files and directories
* Managing users and groups
* File ownership and permissions
* Process monitoring
* Package installation
* SSH configuration
* Basic shell scripting
* Network configuration and troubleshooting

---

## Purpose

This lab exists to build practical skills through experimentation and continuous learning. It complements my professional experience in enterprise IT by providing an environment to explore technologies, networking concepts, Linux administration, and cybersecurity techniques in a safe and controlled setting.

As I continue learning, I plan to expand this repository with additional projects, documentation, and defensive security exercises.

# Cybersecurity Tools Wiki

Welcome to the wiki for the **Cybersecurity Tools Repository**!  
This wiki provides documentation, usage guides, and technical details for each tool in the repository.

---

## Table of Contents

- [Overview](#overview)
- [PasswordChecker](#passwordchecker)
- [BasicFirewall](#basicfirewall)
- [Nimda Packet Generator](#nimda-packet-generator)
- [Installation](#installation)
- [Contributing](#contributing)
- [Security Policy](#security-policy)
- [License](#license)

---

## Overview

This repository contains Python-based tools for basic cybersecurity tasks, including password strength checking, network traffic monitoring, and simple firewall functionality.

---

## PasswordChecker

**Location:** `PasswordChecker/password_checker.py`

A graphical password strength checker built with Tkinter.  
**Features:**
- Calculates password entropy
- Rates password strength (Weak, Moderate, Strong)
- User-friendly GUI

**Usage:**
1. Run the script:
   ```
   python PasswordChecker/password_checker.py
   ```
2. Enter a password and click "Check Strength" to view results.

---

## BasicFirewall

**Location:** `BasicFirewall/basic_firewall.py`

A simple Python firewall that:
- Monitors network traffic in real time
- Enforces whitelist/blacklist rules
- Detects Nimda worm signatures
- Implements rate limiting
- Logs blocking events

**Usage:**
1. Run with root privileges:
   ```
   sudo python BasicFirewall/basic_firewall.py
   ```
2. Configure `whitelist.txt` and `blacklist.txt` as needed.

---

## Nimda Packet Generator

**Location:** `BasicFirewall/nimda_packet.py`

A tool for generating and sending Nimda worm-like packets to test firewall detection.

**Usage:**
1. Edit `target_ip` in the script.
2. Run:
   ```
   python BasicFirewall/nimda_packet.py
   ```

---

## Installation

1. Clone the repository:
   ```
   git clone <repository-url>
   cd cybersecurity
   ```
2. Install dependencies:
   ```
   pip install -r requirements.txt
   ```

---

## Contributing

Contributions are welcome!  
- Fork the repository
- Create a new branch
- Submit a pull request

---

## Security Policy

See [SECURITY.md](../SECURITY.md) for vulnerability reporting and best practices.

---

## License

This project is licensed under the MIT License.  
See the [LICENSE](../LICENSE) file for details.
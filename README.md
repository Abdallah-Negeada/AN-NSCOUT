# 🔍 NSCOUT – Professional Network Inventory Scanner

<img width="1006" height="212" alt="NSCOUT Banner" src="https://github.com/user-attachments/assets/3fe8033f-3ac3-4ad0-a6cd-b6a6393ef274" />

<div align="center">

![Bash](https://img.shields.io/badge/Shell-121011?style=for-the-badge&logo=gnu-bash&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20macOS-blue?style=for-the-badge)

**A powerful, interactive network scanner built with Bash and nmap**

[Features](#-features) • [Installation](#-installation) • [Quick Start](#-quick-start) • [Documentation](#-documentation) • [Contributing](#-contributing)

</div>

---

## 📡 About NSCOUT

**NSCOUT** is a professional, menu-driven network scanner that transforms **nmap** into an intuitive, interactive experience. Whether you're a network administrator, security professional, or DevOps engineer, NSCOUT simplifies host discovery, port scanning, service detection, and OS fingerprinting through a clean, user-friendly interface.

Built from the ground up with **reliability**, **performance**, and **usability** in mind.

---

## ✨ Key Features

### 🎯 Core Capabilities
- **Interactive Menu System** – Real-time target and status display with intuitive navigation
- **Host Discovery** – Ping sweep and ARP discovery (with optional root privileges)
- **Multiple Scanning Profiles**:
  - ⚡ Quick scan (top 1000 ports)
  - 🔧 Common services (SSH, HTTP, HTTPS, DNS, etc.)
  - 🌐 Full TCP scanning
  - 📦 TCP + UDP comprehensive scan
  - 🔐 Service version detection
  - 🖥️ OS fingerprinting and detection
  - 🛤️ Traceroute analysis
  - 📶 IPv6 support

### 🛡️ Advanced Features
- **Full & Deep Inventory Scanning** – Multi-step comprehensive network analysis
- **Smart Target Handling** – Automatic local subnet detection
- **Session-Based File Management** – Automatic cleanup of temporary files
- **Sudo Integration** – Uses root privileges when available for enhanced accuracy (SYN scans, UDP accuracy)
- **Color-Coded Output** – Clear, readable terminal feedback with visual indicators
- **Flexible Input** – Supports single IPs, IP ranges, CIDR notation, and hostnames

---

## 📋 Requirements

| Component | Minimum | Notes |
|-----------|---------|-------|
| **Bash** | 4.0+ | Pre-installed on most Linux/macOS systems |
| **nmap** | Latest | Installer can help install this |
| **Root Access** | Optional | Required for SYN scans (`-sS`), ARP discovery, and accurate UDP scans |

---

## 🚀 Installation

### Option 1: Automatic Installation (Recommended)

Clone and run the installer:

```bash
git clone https://github.com/AhmedEmad-AEM/NSCOUT.git
cd NSCOUT
bash install.sh
```

### Option 2: Manual Installation

1. Clone the repository:
```bash
git clone https://github.com/AhmedEmad-AEM/NSCOUT.git
cd NSCOUT
```

2. Make the main script executable:
```bash
chmod +x nscout.sh
```

3. (Optional) Add to your PATH for global access:
```bash
sudo cp nscout.sh /usr/local/bin/nscout
sudo chmod +x /usr/local/bin/nscout
```

4. Install nmap (if not already installed):

**Ubuntu/Debian:**
```bash
sudo apt-get update
sudo apt-get install nmap
```

**macOS:**
```bash
brew install nmap
```

**CentOS/RHEL:**
```bash
sudo yum install nmap
```

---

## 🎬 Quick Start

### Basic Usage

Run NSCOUT with elevated privileges for full functionality:

```bash
sudo ./nscout.sh
```

Or if installed globally:

```bash
sudo nscout
```

### Interactive Menu Navigation

Once launched, NSCOUT presents a clean menu with options:

1. **Enter Target** – Specify your target (IP, range, or hostname)
2. **Select Scan Profile** – Choose from predefined scanning profiles
3. **Run Scan** – Execute the scan with real-time progress
4. **View Results** – Display detailed scan results
5. **Export Data** – Save results to file
6. **Exit** – Cleanup temporary files and exit

### Example Commands

```bash
# Scan a single host
sudo nscout.sh --target 192.168.1.1

# Scan a subnet
sudo nscout.sh --target 192.168.1.0/24

# Quick scan with minimal output
sudo nscout.sh --target example.com --quick

# Full inventory scan
sudo nscout.sh --target 10.0.0.0/8 --deep
```

---

## 📚 Documentation

### Scanning Profiles Explained

| Profile | Speed | Detail | Use Case |
|---------|-------|--------|----------|
| **Quick Scan** | ⚡⚡⚡ Fast | Basic | Initial discovery, quick checks |
| **Common Services** | ⚡⚡ Medium | Medium | Typical network assessment |
| **Full TCP** | ⚡ Slow | High | Comprehensive port analysis |
| **TCP + UDP** | 🐌 Very Slow | Very High | Complete protocol coverage |
| **Version Detection** | ⚡ Medium | High | Service identification |
| **OS Detection** | ⚡ Slow | High | System fingerprinting |
| **Traceroute** | ⚡⚡ Medium | Medium | Path analysis |

### Output Formats

NSCOUT generates results in multiple formats:

- **Terminal Display** – Color-coded real-time output
- **Text Files** – Plain text reports with timestamps
- **Structured Data** – Easy-to-parse formats for automation

### Understanding Results

- 🟢 **Open** – Service is actively listening
- 🔴 **Closed** – Port is unreachable
- 🟡 **Filtered** – Firewall is blocking the probe

---

## 🔐 Security & Permissions

### Why Root Privileges?

Certain scanning techniques require elevated privileges:

- **SYN Scans (`-sS`)** – Provides stealth and speed
- **ARP Discovery** – More accurate host detection
- **UDP Scans** – Improved accuracy for UDP-based services

### Using Without Root

NSCOUT will gracefully degrade when root access isn't available:

```bash
./nscout.sh  # Without sudo
```

Some advanced scans may be unavailable, but basic TCP scanning will still work.

---

## 📊 Use Cases

### 1. Network Administration
- Inventory network assets
- Monitor for unauthorized services
- Track device statuses

### 2. Security Auditing
- Identify open ports and services
- Detect OS and version information
- Perform vulnerability assessments

### 3. DevOps & Infrastructure
- Verify firewall rules
- Test service deployments
- Validate network connectivity

### 4. Incident Response
- Quickly scan for compromised hosts
- Identify unexpected services
- Collect network baseline data

---

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/AmazingFeature`)
3. **Commit** your changes (`git commit -m 'Add AmazingFeature'`)
4. **Push** to the branch (`git push origin feature/AmazingFeature`)
5. **Open** a Pull Request

### Contribution Ideas
- Additional scanning profiles
- Output format options
- Performance optimizations
- Documentation improvements
- Bug fixes and enhancements

### Code Style
- Use descriptive variable names
- Comment complex logic
- Follow Bash best practices
- Test on both Linux and macOS

---

## 📝 License

This project is licensed under the **MIT License** – see the LICENSE file for details.

---

## 🙋 Support & Troubleshooting

### Common Issues

**Q: "nmap not found" error**
```bash
# Install nmap:
sudo apt-get install nmap  # Debian/Ubuntu
brew install nmap          # macOS
sudo yum install nmap      # CentOS/RHEL
```

**Q: Permission denied**
```bash
chmod +x nscout.sh  # Make script executable
sudo ./nscout.sh    # Run with elevated privileges
```

**Q: Slow scan performance**
- Use Quick Scan for initial checks
- Reduce target scope if scanning large networks
- Run during off-peak hours for production networks

### Getting Help

- 📖 Check the documentation above
- 🐛 [Open an Issue](https://github.com/AhmedEmad-AEM/NSCOUT/issues) for bugs
- 💡 [Start a Discussion](https://github.com/AhmedEmad-AEM/NSCOUT/discussions) for questions

---

## 🌟 Acknowledgments

- Built with **Bash** and powered by **nmap**
- Inspired by the need for better network scanning workflows
- Thanks to the open-source community

*This activity has been created as part of the 42 curriculum by hkhasawn.*

# NetPractice

## Description

NetPractice is a networking exercise from the 42 curriculum designed to introduce the fundamentals of computer networking.

The objective of this project is to solve a series of network configuration problems by correctly assigning IP addresses, subnet masks, default gateways, and routing information. Through ten progressively challenging levels, the project develops an understanding of how devices communicate within and across networks.

During this activity, I learned how to:

- Configure IPv4 addresses.
- Calculate subnet masks.
- Understand network and broadcast addresses.
- Configure default gateways.
- Analyze packet routing.
- Understand how routers and switches connect different networks.
- Troubleshoot network connectivity issues.

---

## Instructions

### Running NetPractice

1. Download the NetPractice archive from the 42 intra.
2. Extract the archive into any directory.
3. Run:

```bash
./run.sh
```

If the script does not work, start a local web server manually:

```bash
python3 -m http.server 49242
```

Then open:

```
http://localhost:49242
```

in your web browser.

---

### Solving the Levels

- Enter your 42 login to generate your personal exercises.
- Complete all 10 levels.
- Press **Check again** to verify your solution.
- Once a level is completed, press **Get my config** to export the configuration.
- Save each exported configuration file.

---

## Repository Structure

```
.
├── README.md
├── level1
├── level2
├── level3
├── level4
├── level5
├── level6
├── level7
├── level8
├── level9
└── level10
```

*(Replace the filenames above with the actual exported configuration filenames if they differ.)*

---

## Submission

The repository must contain:

- README.md
- 10 exported configuration files
  - One configuration file for each completed level
  - All files must be placed in the repository root

---

## Networking Concepts Learned

This project covers several fundamental networking concepts, including:

- TCP/IP Addressing
- IPv4 Addressing
- Subnet Masks
- Network Address
- Broadcast Address
- Default Gateway
- Routing
- Routers
- Switches
- Host Communication
- OSI Model (overview)
- Packet Forwarding
- Network Segmentation

---

## Resources

### Documentation

- RFC 791 — Internet Protocol
- RFC 950 — Subnetting
- Cisco Networking Academy
- MDN Networking Documentation
- Computer Networking: A Top-Down Approach (Kurose & Ross)

### Helpful Articles

- IPv4 Addressing
- Subnetting Explained
- CIDR Notation
- Default Gateway
- Routing Basics
- OSI Model Overview

---

## AI Usage

AI (ChatGPT) was used as a learning assistant during this project.

Specifically, AI was used to:

- Explain networking concepts.
- Explain subnetting calculations.
- Clarify gateway and routing behavior.
- Help understand incorrect configurations.
- Review networking theory.

All exported configurations and final solutions were completed after understanding the networking concepts and verifying the results independently.

---

## Skills Acquired

- Basic Networking
- TCP/IP Fundamentals
- IPv4 Configuration
- Subnetting
- Routing
- Network Troubleshooting
- Logical Problem Solving
- Network Analysis

---

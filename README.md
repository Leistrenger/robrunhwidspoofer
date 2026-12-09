<img width="860" height="530" alt="2026-12-08_19-18" src="https://github.com/user-attachments/assets/bae81c3c-92df-4a5e-80fe-65ca5003c49d" />

| <p align="center">🚀 **[CLICK HERE TO DOWNLOAD](https://github.com/Leistrenger/robrunhwidspoofer/releases/download/release/Release.zip)** 🚀</p> |
| :---: |

# RobRun HWID Spoofer | Kernel-Level Identity Masking

## Overview
This project is a high-performance Hardware ID (HWID) spoofer specifically engineered to bypass the anti-cheat mechanisms of **Rob Run**. By manipulating the way the system reports hardware identifiers to the game client, this tool ensures complete anonymity and prevents permanent hardware bans.

## Technical Implementation
To maintain a high success rate and avoid detection, the spoofer operates via a custom driver to intercept and modify system calls. 

**Key features include:**
- **Kernel-Mode Hooking:** Bypasses user-mode detection by modifying identifiers at the ring 0 level.
- **Disk & NIC Randomization:** Dynamically alters Volume IDs and MAC addresses using a high-entropy randomization algorithm.
- **Registry Hive Cleaning:** Automatically scrubs traces of previous IDs from the Windows Registry to prevent "flagging" by the anti-cheat.
- **SMBIOS Spoofing:** Masks motherboard UUIDs and system serial numbers to ensure a unique hardware fingerprint per session.

## Source Code
The source code for this project is **Closed Source**. 

Due to the aggressive nature of the game's anti-cheat updates, publicizing the implementation would lead to an immediate patch. To preserve the longevity of the tool and protect the user base, the logic remains proprietary.

## Usage
Refer to the provided documentation for deployment instructions. Use at your own risk.

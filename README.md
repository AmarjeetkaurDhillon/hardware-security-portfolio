# Hardware Security Research Portfolio

Technical write-ups on offensive hardware security research conducted as part of MSc Cyber Security at the University of Southampton. Each write-up covers attack methodology, tools used, findings, and defensive recommendations.

## Research Areas

### 1. NFC Card Cloning
Cloning MIFARE Classic contactless smart cards to demonstrate access control vulnerabilities in physical security systems using Proxmark3.

### 2. Correlation Power Analysis (CPA) Side-Channel Attack
Extracting AES-128 secret keys from embedded devices by analysing power consumption during cryptographic operations using ChipWhisperer.

### 3. RF Replay Attack
Capturing and replaying 433MHz radio frequency signals to defeat fixed-code wireless security systems using HackRF One and GNU Radio.

## Live Portfolio

View the full technical write-ups at:
**https://amarjeetkaurdhillon.github.io/hardware-security-portfolio**

## Tools and Hardware

| Tool | Purpose |
|---|---|
| Proxmark3 | NFC/RFID research and card cloning |
| ChipWhisperer | Power analysis and side-channel research |
| HackRF One | Software-defined radio for RF capture |
| GNU Radio | Signal processing and demodulation |
| Universal Radio Hacker | RF protocol reverse engineering |
| MIFARE Classic Tool | NFC card sector reading |

## Key Findings

- MIFARE Classic cards can be fully cloned in under 60 seconds using commodity hardware
- AES-128 keys recoverable in under 5 minutes from unprotected implementations using 1000 power traces
- Fixed-code RF systems vulnerable to replay from distances exceeding 50 metres

## Author

Amarjeet Kaur Dhillon — MSc Cyber Security, University of Southampton

Amazon AWS DC Security Specialist Intern (Sep 2026)

[LinkedIn](https://www.linkedin.com/in/amarjeet-kaur-dhillon-545672214)

[GitHub](https://github.com/AmarjeetkaurDhillon)
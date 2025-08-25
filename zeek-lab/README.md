# Zeek Lab

## Overview
This lab demonstrates the use of **Zeek (formerly Bro)** as a network monitoring and security analysis tool. Zeek is an open-source platform that inspects network traffic, logs security-relevant events, and allows analysts to detect suspicious activity in a network environment.

The lab simulates attacks and network activity in a controlled environment to analyze how Zeek captures and logs security events.

---

## Objectives
- Understand how Zeek monitors network traffic and generates logs.
- Simulate common network-based attacks such as malware activity, phishing, and reconnaissance.
- Analyze Zeek logs (`conn.log`, `dns.log`, `http.log`) to identify suspicious behavior.
- Practice integrating Zeek into a SOC-style workflow for detection and analysis.

---

## Tools and Environment
- **Zeek** (Open-source network monitoring tool)
- **Ubuntu VM** – Host for Zeek sensor
- **Windows VM** – Target/victim for attack simulations
- Optional: Integration with Wazuh, Splunk, or other log analysis platforms

---

## Learning Outcomes
- Ability to set up Zeek on a Linux environment.
- Familiarity with Zeek logs and basic network threat analysis.
- Experience creating custom Zeek scripts for monitoring and alerting.
- Understanding how network traffic can indicate malicious activity in a simulated lab.

---

## Getting Started
1. Set up an **Ubuntu VM** for Zeek installation.
2. Configure a **Windows VM** or other virtual targets to generate network traffic.
3. Follow the provided setup and simulation instructions to run attacks and analyze logs.
4. Explore Zeek’s logs and scripts to identify and document network anomalies.

---

## References
- [Zeek Official Website](https://zeek.org/)
- [Zeek Documentation](https://docs.zeek.org/en/current/)
- [Zeek GitHub Repository](https://github.com/zeek/zeek)

---

*This lab is intended for educational purposes in a controlled virtual environment.*

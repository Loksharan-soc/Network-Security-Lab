
# Zeek Installation Guide

This document explains how to install **Zeek 8.0.0** on an Ubuntu VM.  
Zeek is a powerful network security monitoring tool used for analyzing network traffic and generating detailed logs.

---

##  Prerequisites

- Ubuntu 22.04 LTS (Jammy) or later
- Root or sudo privileges
- Internet access

---

##  Step 1: Install Required Dependencies

Before building Zeek, install all required libraries:

```bash
sudo apt update
sudo apt install -y \
    cmake make gcc g++ flex bison \
    libpcap-dev libssl-dev python3 python3-dev \
    swig zlib1g-dev
```

---

##  Step 2: Download Zeek Source

```bash
cd ~
wget https://download.zeek.org/zeek-8.0.0.tar.gz
tar -xvzf zeek-8.0.0.tar.gz
cd zeek-8.0.0
```

---

## 🛠 Step 3: Build Zeek

```bash
./configure
make -j$(nproc)
sudo make install
```

---

##  Step 4: Verify Installation

Check if Zeek is installed correctly:

```bash
zeek --version
```

Expected output:

```
zeek version 8.0.0
```

---

##  Step 5: Test Zeek Capture

Run Zeek on a network interface (replace `eth0` with your interface name from `ip a`):

```bash
sudo zeek -i eth0
```

After a few seconds, stop with `CTRL+C`. You should see log files:

```bash
ls -l *.log
cat conn.log | head
```

---

##  Next Steps

- Configure **ZeekControl** for better management:
  ```bash
  zeekctl deploy
  zeekctl status
  ```
- Integrate Zeek logs into **Wazuh**, **Splunk**, or other SIEM tools.
- Explore Zeek scripts in `/usr/local/zeek/share/zeek/policy/`.

---

## Troubleshooting

- If you see missing library errors during `./configure`, make sure all dependencies are installed.
- If you attempted an install and failed, clear the build cache:
  ```bash
  make distclean
  ```

---

 **Reference**: [Zeek Documentation](https://docs.zeek.org/en/current/get-started.html)

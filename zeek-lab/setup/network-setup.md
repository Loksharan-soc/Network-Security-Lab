# Zeek Lab Network Setup

This document describes the network configuration for the Zeek lab. It ensures that Zeek can monitor traffic from your Windows VM in a safe, isolated environment.

---

## 1. Network Type

For this lab, we recommend using **Internal Network** in VirtualBox:

* Isolated network for lab VMs only.
* Safe for testing attacks or malware without affecting your host network.
* Allows Zeek VM to see all traffic from Windows VM.

Alternative options:

| Type              | Description                              | Pros / Cons                       |
| ----------------- | ---------------------------------------- | --------------------------------- |
| Internal Network  | VMs can only communicate with each other | Safe, isolated                    |
| Host-Only Network | VMs + host can communicate               | Slightly more flexible            |
| Bridged Network   | VMs share host’s physical LAN            | Riskier, can see real LAN traffic |

---

## 2. VM Network Configuration

### **Ubuntu Zeek VM**

* Network Adapter 1: `Internal Network`
* Network Name: `lab-net` (must match Windows VM)
* Promiscuous Mode: `Allow All`
* IP Address: `192.168.56.10/24`
* Gateway: Leave empty (for isolated lab)

### **Windows VM**

* Network Adapter 1: `Internal Network`
* Network Name: `lab-net`
* IP Address: `192.168.56.20/24`
* Gateway: Leave empty

> Ensure both VMs are on the **same network name** and subnet.

---

## 3. Testing Connectivity

From **Ubuntu Zeek VM**:

```bash
ping 192.168.56.20
```

From **Windows VM**:

```powershell
ping 192.168.56.10
```

* Successful ping confirms the VMs can communicate.
* Zeek will now be able to capture Windows VM traffic.

---

## 4. Identifying the Zeek Interface

On the Ubuntu VM, run:

```bash
ip a
```

* Look for the interface connected to `192.168.56.10`.
* Common names: `eth0`, `enp0s3`.

---

## 5. Capturing Traffic in Zeek

Run Zeek on the identified interface:

```bash
sudo zeek -i eth0
```

* Replace `eth0` with your actual interface.
* Logs are generated in `/usr/local/zeek/logs/current`.

---

## 6. Optional: Forwarding Logs to Your Lab Folder

To keep logs organized:

```bash
mkdir -p ~/zeek-lab/logs
cp /usr/local/zeek/logs/current/* ~/zeek-lab/logs/
```

---

## 7. Notes

* Only run Zeek in **promiscuous mode** if you want full visibility of the lab network.
* You can add more VMs later, but ensure all are in the same internal network.
* Do not connect this lab network to the internet for safety.

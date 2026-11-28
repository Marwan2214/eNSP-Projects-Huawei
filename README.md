# Huawei eNSP Network Labs & Projects

![eNSP](https://img.shields.io/badge/Simulator-Huawei_eNSP-blue)
![Datacom](https://img.shields.io/badge/Track-Datacom-green)
![Level](https://img.shields.io/badge/Level-HCIA%20%7C%20HCIP%20%7C%20Projects-red)

## 📌 About This Repository
This repository is a comprehensive collection of my practical network labs, topologies, and projects built using **Huawei eNSP** (Enterprise Network Simulation Platform). 

**Note:** This is **NOT** a coding repository. These are hands-on networking labs covering Routing, Switching, Security, and Services based on Huawei Datacom technologies.

## 📂 Repository Structure
The repository is organized into the following main folders:

1.  **`DEPI Graduation Project`:** The final capstone project for the Digital Egypt Pioneers Initiative (DEPI). It includes a full enterprise network design (VLANs, OSPF, VRRP, AAA, ACLs, WLAN, STP, Eth-Trunk) with documentation and topology images.
2.  **`HCIA-Datacom LABs`:** Practical lab exercises for the HCIA-Datacom curriculum. Each folder contains a `.rar` file with the eNSP topology and configurations for topics like OSPF, NAT, VLANs, STP, ACL, DHCP, etc.
3.  *(Coming Soon)* **`HCIP-Datacom LABs`:** Advanced labs for the HCIP track.
4.  *(Coming Soon)* **`Personal Projects`:** Self-initiated networking projects and scenarios.

---

## 🛠️ Tools & Requirements

### Software Required:
To run these labs successfully, you **must** install the following tools. Please use the specific versions provided in the video linked below to ensure compatibility:
1.  **WinPcap** (for packet capture support).
2.  **Wireshark** (for analyzing captured packets).
3.  **Oracle VM VirtualBox** (eNSP uses it to run virtual devices like routers).
4.  **Huawei eNSP** (The main simulator).

### ⚠️ Important Note for Windows 11 Users:
Newer versions of Windows 11 have strict Core Isolation / Memory Integrity security features. These features often prevent VirtualBox and eNSP from starting or capturing packets correctly.

*   **Recommendation:** If you face issues running the labs, it is highly recommended to use **Windows 10** or an **older version of Windows 11** where these security restrictions are less aggressive.
*   **If you are on Windows 11:** You need to disable "Core Isolation" and "Memory Integrity" from Windows Security settings to allow VirtualBox and eNSP to work properly.

### 📥 Download & Installation:
Since Huawei has officially discontinued support for eNSP, finding the correct compatible versions can be tricky. 
To download the required software and learn how to install and configure them step-by-step, please watch this tutorial video:
👉 **[Watch the Installation Guide on YouTube](https://youtu.be/32aGKBDEWMg?si=ZL8nVzbV4rFAAZ1O)**
*(All installation files and the exact versions used are available in the video description).*

---

## 🚀 How to Use / Run the Labs
1.  Navigate to the specific lab folder (e.g., `HCIA-Datacom LABs -> OSPF`).
2.  Download the `.rar` file and extract it.
3.  Open the extracted `.topo` file using **Huawei eNSP**.
4.  Select all devices (Ctrl+A) and click the **Start** button (Play icon) to boot the devices.
5.  Double-click any device to open its CLI and start configuring / verifying the lab.

## 👨‍💻 Author
**Marwan El-Khatib**
*   Network Administrator & Python Enthusiast
*   DEPI Huawei Network Administrator Track Graduate
*   [My GitHub Profile](https://github.com/Marwan2214)

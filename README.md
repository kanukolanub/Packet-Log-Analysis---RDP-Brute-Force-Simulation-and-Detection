# Packet-Log-Analysis---RDP-Brute-Force-Simulation-and-Detection
# RDP Brute-Force Simulation & Detection Homelab

This repository documents a cybersecurity homelab exercise focused on simulating and detecting an RDP brute-force attack. The project demonstrates a multi-layered approach to incident investigation, correlating network, protocol, and host-level logs to create a complete picture of an attack.

The goal of this lab was to sharpen my skills as a security analyst by using standard tools to detect and analyze a common threat.

## 🎯 Lab Objective

To simulate a real-world RDP brute-force attack and then detect it by correlating evidence from three distinct sources:

1.  **Network Capture (Wireshark):** Analyzing raw network traffic for anomalies.
2.  **Protocol-Level Logs (Zeek):** Generating high-level, human-readable logs from network traffic.
3.  **Host-Level Event Logs (Windows):** Investigating logs on the target machine for signs of unauthorized access attempts.

## 🛠️ Tools & Technologies Used

-   **Attacker Machine:** Kali Linux
    -   `xfreerdp`: An RDP client used to launch the brute-force attack.
-   **Target Machine:** Windows Server / Windows 10/11
    -   `Windows Event Viewer`: The tool used to analyze host-level security logs.
-   **Detection & Analysis Tools:**
    -   `Wireshark`: Network protocol analyzer to capture and inspect packets.
    -   `Zeek`: A powerful network security monitoring tool that generates logs from network traffic.

## ⚙️ Lab Walkthrough

### 1. Attack Simulation

Using `xfreerdp` on the Kali Linux machine, I launched a series of brute-force login attempts against the Windows target. The command and methodology are detailed in the [Walkthrough document](docs/walkthrough.md).

### 2. Network-Level Analysis

-   **Wireshark:** A network capture was performed on the Windows machine's interface during the attack. Analysis focused on filtering for RDP traffic (TCP port 3389) and observing the high volume of connection attempts from the attacker's IP address.
-   **Zeek:** Zeek was configured to monitor the network interface. It successfully generated detailed `conn.log` and `rdp.log` files. The `rdp.log` in particular showed numerous failed login attempts, providing a clear network-level footprint of the attack.

### 3. Host-Level Analysis (Windows Event Logs)

On the Windows target machine, the Security log was analyzed using the **Windows Event Viewer**. I specifically focused on **Event ID 4776**, which logs attempts to validate account credentials. The presence of a high number of these events with a failure status (e.g., `Failure Code 0x18`) from the attacker's IP address was a direct indicator of the brute-force attempt.

### 4. Correlation & Conclusion

By correlating the findings from all three sources, a clear picture of the attack was formed.
-   **Wireshark** showed the high-volume traffic.
-   **Zeek** provided a summary of failed RDP sessions.
-   **Windows Event Viewer** provided definitive proof of failed credential validation attempts on the host itself.

This project underscores the importance of a layered security monitoring strategy and the skills required to connect the dots across different security tools.



---

**Author:** [Your Name]
**LinkedIn:** [Link to your LinkedIn Profile]

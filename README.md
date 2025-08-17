# Security Information and Event Management (SIEM) with Splunk

This repository contains a comprehensive guide to setting up a **Security Information and Event Management (SIEM)** lab using **Splunk Enterprise** in a virtualized environment. The project's primary objective is to demonstrate the end-to-end process of collecting, analyzing, and managing security-related data from various systems. This hands-on lab provides a robust, self-contained solution for learning about real-time security monitoring, proactive threat detection, and detailed forensic investigation. By building this lab, you will gain practical experience that is highly valuable in the cybersecurity field.

## What is a SIEM?

SIEM is a sophisticated cybersecurity approach that seamlessly integrates two distinct but complementary disciplines: **Security Information Management (SIM)** and **Security Event Management (SEM)**. The fundamental goal is to provide a unified, holistic view of an organization's security posture by centralizing and correlating security data from across the entire IT infrastructure. This integration allows for a much more effective and efficient response to security threats.

Key functions of a SIEM system include:

* **Centralized Data Collection:** A SIEM's power lies in its ability to aggregate log data from a wide variety of sources. This includes, but is not limited to, logs from network devices (routers, switches), security tools (firewalls, intrusion detection systems), servers (Windows, Linux), and applications. By pulling all this data into a single repository, a SIEM eliminates the need for security analysts to manually sift through logs on multiple, disparate systems.

* **Real-time Monitoring:** A SIEM system provides continuous, real-time monitoring of security events. It is constantly ingesting new data streams and comparing them against pre-defined rules and baselines. This immediate visibility allows for the quick detection of potential threats or anomalies as they occur, reducing the "dwell time" of an attacker within a network.

* **Correlation and Analysis:** This is a SIEM's most powerful feature. The system doesn't just collect logs; it intelligently correlates seemingly unrelated events from different sources. For example, a failed login attempt on a web server might not be suspicious on its own. However, if the SIEM correlates that event with a simultaneous alert from a firewall indicating a port scan from the same IP address, it can flag this as a potential brute-force attack, which warrants immediate investigation.

* **Incident Detection and Response:** By correlating events and identifying suspicious activity, a SIEM can automatically generate prioritized alerts. These alerts provide security teams with actionable insights, allowing them to focus on the most severe and time-sensitive threats first. The SIEM acts as a mission control center, guiding the incident response process and ensuring that critical events are not overlooked.

* **Forensic Investigation:** Beyond real-time alerting, a SIEM serves as an invaluable tool for post-incident analysis. It stores a historical archive of all collected logs, which can be queried and analyzed to trace the origins of an attack, understand the scope of a compromise, and determine the exact sequence of events. This capability is crucial for both security breach investigations and for gathering evidence for legal or compliance purposes.

## Network Topology

This lab environment is meticulously designed to simulate a typical enterprise network, providing a realistic and practical learning experience. The virtual network topology demonstrates how different machines and security tools interact to form a cohesive defensive posture.

* **Splunk Server:** This is the heart of the SIEM lab. It is a Linux-based virtual machine (VM) running **Splunk Enterprise**. All logs from the other machines in the lab are forwarded to this server, where they are indexed, stored, and made available for powerful searching, reporting, and dashboard creation.

* **NAT Network:** This is a completely private and isolated network segment within VirtualBox. All the virtual machines in the lab are connected to this network. This isolation is a key security measure, ensuring that any simulated attacks or configurations within the lab do not impact your host machine or your home network.

* **Attacker Machine (Kali):** A Kali Linux VM is included as a simulated threat actor. This machine is used to perform penetration tests and launch a variety of attacks (e.g., port scans, vulnerability exploits) to test the effectiveness of the security tools. By playing the role of the attacker, you can gain a deeper understanding of how malicious activities appear in the logs.

* **Linux Server (GUI):** A general-purpose Linux machine with a graphical user interface. This machine serves as a representative client or server within the protected network. You can use this machine to generate benign network traffic and observe how Splunk distinguishes it from malicious activity.

* **Target Machine (Windows):** A Windows VM that represents a critical asset within the network that needs to be protected and monitored. It is configured to send its security logs to the Splunk Server via a **Universal Forwarder**. This is a realistic representation of how security events from Windows workstations are often collected in an enterprise setting.

* **Splunk Universal Forwarder:** This is a lightweight, purpose-built Splunk agent deployed directly on the Windows machine. Its sole job is to efficiently collect log data from the local machine and securely forward it to the Splunk Server, even over low-bandwidth connections. The Universal Forwarder has minimal system overhead, making it ideal for deployment on a large number of endpoints.

## Setup Instructions

### 1. Setting up the Splunk Server

This is the foundational phase of the project, focusing on creating the environment for your Splunk instance.

* **VirtualBox Installation:** Begin by downloading and installing the latest version of Oracle VirtualBox. It's a free and powerful hypervisor that will allow you to run multiple virtual machines on your computer.

* **VM Creation:** Create a new virtual machine that will host Splunk Enterprise. Splunk is resource-intensive, so it's crucial to allocate sufficient resources. We recommend at least 2GB of RAM and a 40GB dynamically allocated hard disk to accommodate logs. This ensures a smooth and responsive experience.

* **NAT Network Configuration:** Within VirtualBox, navigate to `File > Host Network Manager` to create a new NAT network. This network will provide a private, isolated IP address range (e.g., `192.168.10.0/24`) for your lab machines, ensuring they can communicate with each other but are not exposed to your home or corporate network.

* **Static IP Address:** Assign a static IP address to the Splunk Server VM within the NAT network. A static IP (e.g., `192.168.10.10`) is essential for reliable communication, as other machines (like the Windows VM) will need to know its exact address to forward logs.

### 2. Installing Splunk Enterprise

With the server VM ready, you can now proceed with the software installation.

* **Download Splunk:** Obtain the Splunk Enterprise Debian package (`.deb`) for Linux (64-bit) directly from the official Splunk website. A free trial license is available and is more than sufficient for this lab environment. The `.deb` format is specifically for Debian/Ubuntu-based Linux distributions, which are a common choice for this type of project.

* **Installation:** Once the download is complete, use the `sudo apt install ./splunk<version>.deb` command in your terminal. The `apt` package manager will handle all the necessary dependencies and unpack the Splunk files to the `/opt/splunk` directory.

* **First-time Setup:** After the installation finishes, you must start the Splunk service for the first time. The command `sudo /opt/splunk/bin/splunk start --accept-license` initiates the service and requires you to create an administrator password. This is a crucial security step to protect your Splunk instance.

### 3. Setting Up the Target Windows Machine

To make this a true SIEM lab, you need to collect data from an endpoint.

* **Static IP:** Configure a static IP address for the Windows VM as well (e.g., `192.168.10.100`). This ensures that the Splunk Universal Forwarder can maintain a consistent connection with the Splunk Server.

* **Deploy Splunk Universal Forwarder:** Download and install the Splunk Universal Forwarder from the Splunk website. During the installation wizard, you will be prompted to enter the IP address of your Splunk Server (`192.168.10.10`) and the default receiving port (`9997`). The forwarder will then be configured to send all selected log data to that destination.

* **Install and Configure Sysmon:** **Sysmon** (System Monitor) is a Sysinternals utility that provides highly detailed, high-fidelity logging of system activity on Windows. It's a gold standard for endpoint security monitoring. Configure Sysmon with a specific rule set (often in XML format) to capture key security events, such as process creation, network connections, and file modifications.

* **Configure Inputs:** Create an `inputs.conf` file, which is a key Splunk configuration file. In this file, you will specify which Windows event logs (including Sysmon's) should be collected and forwarded to Splunk. This is where you tell the Universal Forwarder exactly what data you want to collect from the endpoint.

### 4. Connecting the Universal Forwarder to Splunk

This is the final step to make the entire data pipeline operational.

* **Create Index:** In the Splunk Web Interface, navigate to `Settings > Indexes` and click "New Index." Give the new index a descriptive name, like `endpoint`, to logically separate the logs from your Windows machine from other data sources.

* **Forwarding & Receiving:** Go to `Settings > Forwarding and Receiving > Configure receiving`. Add a new receiving port, specifying `9997`. This tells the Splunk Server to listen on this port for incoming data from any Universal Forwarders.

* **Search and Reporting:** With the forwarder running and the receiver configured, you can now begin to search your data. In the Splunk Search & Reporting app, use the search query `index="endpoint"` to see all the collected data from the Windows VM. From here, you can create reports, alerts, and dashboards to visualize and analyze the security events.

## Contributing

Your contributions are highly valued! If you encounter any issues, have suggestions for improvements, or wish to expand this guide with new content (for example, tutorials on creating advanced search queries, building interactive dashboards, or integrating additional tools), please feel free to open a pull request.

## License

This project is open-source and available under the MIT License.

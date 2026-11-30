# Introduction to SIEM

<img width="921" height="801" alt="image" src="https://github.com/user-attachments/assets/7e0f6088-3ddb-4897-884d-6eca1f81ed9a" />

Multiple devices in a network communicate with each other and, most of the time, with the Internet through a router. The image shows an example of a simple network made up of several Linux and Windows endpoints, a data server, and a web server. These devices continuously generate logs of the activities that occur on them, which is why they are also called log sources. Logs serve as a trail of all activity and are extremely helpful for identifying malicious behavior and for general troubleshooting. Log sources are mainly divided into two categories:

### 1. Host-Centric Log Sources

These log sources capture events that occur within or are related to a host. Devices that generate host-centric logs include Windows and Linux systems, servers, and similar machines. Some examples of host-centric logs are:

- A user accessing a file
- A user attempting to authenticate
- A process execution
- A process adding, editing, or deleting a registry key or value
- PowerShell execution

### 2. Network-Centric Log Sources

Network-related logs are generated when hosts communicate with each other or access the Internet, for example to visit a website. Devices that generate network-centric logs include firewalls, IDS/IPS systems, routers, and similar devices. Some examples of network-centric logs are:

- An SSH connection
- A file being accessed via FTP
- Web traffic
- A user accessing company resources through a VPN
- Network file sharing activity

Together, these host-centric and network-centric log sources constantly create numerous logs in a network. It may seem straightforward: log sources generate logs, we analyze them, and we identify malicious activity. In practice, it is not that simple, and several challenges get in the way. Some of them are:

- **Numerous Log Sources**: A network has many log sources, and together they generate hundreds of events per second. These logs are scattered across different devices, so examining them one device at a time during an incident can be tedious.
- **No Centralization**: Logs stay on the machines that generate them, so analyzing logs from multiple sources may require connecting to each one via SSH, RDP, and similar methods. This is very inefficient and can waste valuable time during an investigation.
- **Limited Context**: Individual logs cannot tell the whole story of an activity. During an incident, the activity on each log source may look harmless on its own, but correlating the logs can reveal a very different picture. For instance, a file access event on a system is generally normal. However, correlating other log sources might show that the file was accessed by a user who reached that machine through lateral movement after compromising another machine in the network.
- **Limited Analysis**: Log sources produce numerous logs every second, and manually analyzing all of them to spot abnormal activity is nearly impossible for humans. Realistically, analysts will miss many important logs simply because of the sheer volume.
- **Format Issues**: Different log sources generate logs in different formats. Analysts would need to know every one of them to analyze the logs, which is extremely difficult when a network has numerous log sources.

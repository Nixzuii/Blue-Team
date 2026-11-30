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

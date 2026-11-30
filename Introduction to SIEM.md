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

**Security Information and Event Management (SIEM)** is a security solution that collects logs from various log sources, standardizes them into a consistent format, correlates them, and detects malicious activity using detection rules.

<img width="733" height="729" alt="image" src="https://github.com/user-attachments/assets/6f434582-f940-44bd-bee4-87dbb0c9d574" />

## Features of SIEM

A **SIEM** not only solves the issues discussed in the previous task but also adds capabilities that strengthen security operations. Some of its core features are:

- **Centralized Log Collection**: SIEM gathers logs from all sources (endpoints, servers, firewalls, etc.) and brings them together in one place. The logs are pulled in through lightweight agents or APIs, which removes the need to log in to each machine individually to analyze its logs.
- **Normalization of Logs**: Raw logs come in different formats and sizes, and a Windows log does not look like a Linux log. Because a SIEM centralizes the logs, it also breaks them down into fields and presents them in one consistent format. Breaking a log into fields for easier understanding is called parsing, and converting logs from various sources into one consistent format is called **normalization**.
- **Correlation of Logs**: Individual logs are not very useful on their own. A SIEM correlates logs from different sources and finds relationships between them, which helps identify malicious activity by analyzing its pattern. For instance, consider the following activities on a system within a 5-minute window:

  - Haris logs in via VPN from an IP address he has never used before
  - Haris accesses some documents on a shared drive
  - Haris executes a PowerShell script
  - The system makes an outbound network connection
 
Assessed individually, these activities look fine, but the SIEM correlates them and can point to potential data exfiltration resulting from compromised VPN credentials.

- **Real-time Alerting**: SIEM detects malicious activity based on the rules it contains. Many rules come by default, and analysts can also write new detection rules to match their requirements and improve future detections. When the conditions of a rule are met, an alert is triggered and the analysts are notified, after which they can investigate the alert within the SIEM platform.
- **Dashboards and Reporting**: Dashboards are among the most important components of a SIEM. After the data has been normalized and ingested, the SIEM presents a summary of the analysis as actionable insights through multiple dashboards. Each SIEM comes with some default dashboards and lets you create custom ones. Some of the information commonly found on a dashboard includes:
  - Alert highlights
  - System notifications
  - Health alerts
  - List of failed login attempts
  - Count of events ingested
  - Rules triggered
  - Top domains visited

## Log Sources

Every device in a network generates some kind of log whenever an activity takes place on it, such as a user visiting a website, connecting over SSH, or logging into a workstation. Let's look at what the logs of some common network devices look like.

### Windows Machine

Windows records every event, and these events can be viewed through the Event Viewer. Each type of logged activity is assigned a unique ID, which makes it easier for analysts to examine and track events. To view events on a Windows system, type `Event Viewer` in the search bar. This opens the tool where the different logs are stored and can be browsed, as shown below. Logs from all Windows endpoints are forwarded to the SIEM solution for monitoring and better visibility.

<img width="1914" height="1078" alt="image" src="https://github.com/user-attachments/assets/9abc8d50-06b6-401c-9167-7c4cf1340d9d" />

### Linux Machine

Linux stores logs for events, errors, warnings, and more. These logs are then ingested into a SIEM for continuous monitoring. Some common locations where Linux stores logs are:

- /var/log/httpd: Contains HTTP request and response logs as well as error logs.
- /var/log/cron: Stores events related to cron jobs.
- /var/log/auth.log and /var/log/secure: Store authentication-related logs.
- /var/log/kern: Stores kernel-related events.

Here is a sample of a cron log:

```bash
May 28 13:04:20 ebr crond[2843]: /usr/sbin/crond 4.4 dillons cron daemon, started with loglevel notice
May 28 13:04:20 ebr crond[2843]: no timestamp found (user root job sys-hourly)
May 28 13:04:20 ebr crond[2843]: no timestamp found (user root job sys-daily) 
May 28 13:04:20 ebr crond[2843]: no timestamp found (user root job sys-weekly) 
May 28 13:04:20 ebr crond[2843]: no timestamp found (user root job sys-monthly
Jun 13 07:46:22 ebr crond[3592]: unable to exec /usr/sbin/sendmail: cron output for user root job sys-daily to /dev/null
```

### Web Server

It is important to monitor all requests and responses going in and out of a web server to catch potential web attack attempts. On Linux, Apache logs are commonly written to `/var/log/apache2` or `/var/log/httpd`. Here is an example of Apache logs:

```bash
192.168.21.200 - - [21/March/2022:10:17:10 -0300] "GET /cgi-bin/try/ HTTP/1.0" 200 3395 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/98.0.4758.102 Safari/537.36"
127.0.0.1 - - [21/March/2022:10:22:04 -0300] "GET / HTTP/1.0" 200 2216 "-" "curl/7.68.0"
```

<img width="850" height="561" alt="image" src="https://github.com/user-attachments/assets/ec2af6ba-d59d-4049-b703-8447992fc35a" />

## Log Ingestion

All of these logs hold a wealth of information and can help identify security issues. Each SIEM solution has its own way of ingesting logs. Some common methods are explained below:

1. **Agent / Forwarder**: SIEM solutions provide a lightweight tool called an agent (called a forwarder in Splunk) that is installed on the endpoint. It is configured to capture the important logs and send them to the SIEM server.
2. **Syslog**: Syslog is a widely used protocol for collecting data from systems such as web servers and databases and sending it in real time to a centralized destination.
3. **Manual Upload**: Some SIEM solutions, such as Splunk and ELK, allow users to ingest offline data for quick analysis. Once ingested, the data is normalized and made available for analysis.
4. **Port Forwarding**: A SIEM can also be configured to listen on a specific port, and the endpoints then send their data to the SIEM instance on that port. 

## Behind the Triggered Alerts

SIEM detects threats by correlating logs from log sources and triggering alerts. Now let's look at the logic behind these detections.

### Detection Rules

A SIEM uses detection rules to catch threats. These rules play an important role in detecting threats in time, so analysts can act quickly. A detection rule is essentially a logical expression that triggers an alert when its conditions are met. A few examples:

- If a user has five failed login attempts within 10 seconds, raise an alert for `Multiple Failed Login Attempts`
- If a login succeeds after multiple failed attempts, raise an alert for `Successful Login After Multiple Failed Attempts`
- Alert every time a user plugs in a USB device (useful when USB use is restricted by company policy)
- If outbound traffic exceeds 25 MB, raise an alert for a potential data exfiltration attempt (the threshold usually depends on company policy)

### How Is a Detection Rule Created?

To explain how a rule works, consider the following event log use cases.

- **Use Case 1: Event log clearing**: Adversaries often delete logs during the post-exploitation phase to cover their tracks. Event ID 104 is logged every time a user clears the event logs, so a rule can be built on it:    

  *Rule*: If the log source is WinEventLog AND the Event ID is 104, trigger an alert Event Log Cleared
- **Use Case 2: The `whoami` command**: Adversaries commonly run commands like `whoami` after exploitation or privilege escalation. The following fields are useful for this rule:
  - Log source: The source capturing the event logs
  - Event ID: The ID associated with process execution. Here, Event ID 4688 is the right choice.
  - **NewProcessName**: The process name to look for    
  If the log source is WinEventLog AND the EventCode is 4688 AND the NewProcessName contains `whoami`, trigger an alert `WHOAMI Command Execution Detected`    
  As discussed in the previous task, field-value pairs are important. Detection rules watch the values of specific fields to decide when to trigger, which is why ingesting normalized logs matters.

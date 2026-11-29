# What is EDR

**Endpoint Detection and Response (EDR)** is a security tool that is designed to monitor, detect and respond to advanced threat at an endpoint level. Companies have devices such as employee systems inside as well as outside the companies network perimeter (eg: Remote employee). It will be easy to secure the devices inside the company network but not easy for the devices outside the company network perimeter. To ensure these endpoint devices are protected even out of the network, we need a security solution that guards all devices in different areas and is capable of fighting advanced threats. **Endpoint Detection and Response (EDR)** is a security solution that offers deep-level protection for endpoints. No matter where the endpoints are, the EDR will make sure they are monitored constantly and threats are detected.

EDR has three main features, which can also be referred to as the three pillars of an EDR solution.

<img width="1639" height="883" alt="image" src="https://github.com/user-attachments/assets/005dc77f-d398-4b1d-8a7f-0676cb3cdfa4" />

### 1. Visibility

Effective analysis depends heavily on how much visibility the analyst has into endpoint activity, and this is one of the features that sets EDR apart from other endpoint security solutions. EDR offers an impressive depth of visibility. It gathers detailed telemetry from endpoints, including process activity, registry changes, file and folder modifications, user actions, and more. This data is then presented to the analyst in a clear, structured format. Analysts can view the full process tree along with a complete timeline of the sequence of actions. They can also access the historical data of any endpoint for threat hunting or other investigative purposes. As a result, every detection in EDR comes with full context.

### 2. Detection

EDR's detection capabilities outperform those of traditional security tools. It combines signature-based detection with behavior-based detection, which catches suspicious activity such as unexpected user actions. Using modern machine learning, it learns what normal behavior looks like and immediately flags any deviation from that baseline. It can also detect fileless malware that operates solely in memory. In addition, it lets security teams add their own custom IOCs (Indicators of Compromise) to strengthen threat detection.

### 3. Response

EDR also gives analysts the ability to act on the threats it detects, and these actions can be performed on any endpoint directly from the central EDR console. Imagine receiving a detection that tells you exactly when, where, and what happened, and then having to choose the best response. Depending on the situation, you might isolate an entire endpoint, terminate a malicious process, or quarantine suspicious files. You can also connect to the host remotely and run commands yourself. All of this can be done without leaving the EDR console.

## Why do we need EDR when we already have an Antivirus (AV) on the endpoints?

Both AV and EDR aim to protect the endpoint they are installed on, but they differ in the depth of protection they offer. Imagine an airport as the endpoint that needs protecting. One layer of defense is the immigration check, where passports are verified as people arrive. This check (the AV) compares each passport against a database of known criminals, and if there is a match, the person is stopped and caught. It sounds like solid protection, doesn't it?  

But what if someone with no criminal record, who looks completely harmless, tries to enter? The immigration check lets them through. And what if that person is actually a professional thief trained to slip past basic security? Now the airport has a threat inside that nobody has detected.

This is where the EDR comes in. In our analogy, the EDR is the team of security officers stationed inside the airport (the endpoint), constantly watching the CCTV cameras and motion sensors. Compared with the immigration check (AV), these officers (EDR) add a much deeper layer of protection. Even if someone gets past immigration, the officers keep observing what they do, asking questions like:

- Are they wandering near restricted areas?
- Is their behaviour suspicious?
- Are they leaving their bags unattended?

If something seems wrong, the officers can step in directly or alert airport management with a complete account of what happened.  

In the same way, an AV can catch basic threats, but advanced threats that slip past standard detection need an EDR. Unlike an antivirus's basic signature-based detection, an EDR continuously monitors and records endpoint behavior. It also gives organization-wide visibility: if a suspicious file is found on one endpoint, the EDR can check for it across all other endpoints too.  

To see the difference in practice, let's walk through an advanced attack step by step and compare how an AV and an EDR respond at each stage.

- **Step 1**: A user receives a phishing email containing a Word document with a malicious macro (VBA script)
- **Step 2**: The user downloads and opens the document
- **Step 3**: The macro executes silently and spawns PowerShell
- **Step 4**: The macro runs an obfuscated PowerShell command to download a sophisticated second-stage payload
- **Step 5**: The payload is injected into a legitimate svchost.exe process
- **Step 6**: The attacker gains remote access to the system

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/45530215-f0e6-4b9b-b4f0-3d11588f5166" />  

| Attack Steps | AV's Response | EDR's Response |
| :--- | :--- | :--- |
| Step 1 | Does nothing if the downloaded file has no previous signature in the database | Logs the file download activity and monitors it |
| Step 2 | Does nothing upon the opening of the document since winword.exe is a legitimate utility | Records the execution of winword.exe and keeps monitoring |
| Step 3 | Does nothing if the executed macro has no previous signature | Detects and flags the macro execution due to the unusual parent-child relationship of winword.exe and PowerShell.exe processes |
| Step 4 | Typically, AVs will not detect obfuscated PowerShell scripts | Flags the obfuscated script execution |
| Step 5 | Will not flag malicious injection into svchost.exe since it does not monitor the memory injections | Detects Process Injection in svchost.exe |
| Step 6 | Lacks Network Level Visibility | Flags the unexpected behaviour of svchost.exe, making an outbound connection |
| Final Action | May be marked as clean | Generates an alert with the full attack chain and enables the analyst to take actions from within the EDR |

> **Note**: Some modern AVs may have more enhanced visibility and detection. However, an EDR is ahead as it levels up the detection and response in an endpoint.  

## How EDR Works?

<img width="1690" height="775" alt="image" src="https://github.com/user-attachments/assets/f70817b1-2559-45ca-8b4b-83567f482236" />

### Agents

Multiple endpoints can be integrated with an EDR and managed through a centralized console. To make this possible, EDR agents must be deployed on each of those endpoints. These agents are also called sensors, and they act as the eyes and ears of the EDR. Their job is to sit on the endpoint and monitor all activity, sending detailed information about it to the central EDR console in real time. Agents can also perform basic signature-based and behavior-based detections on their own and forward the results to the console, which then triggers alerts.

### EDR Console

The detailed data sent by the EDR agents is correlated and analyzed using complex logic and machine learning algorithms, and it is matched against threat intelligence. The console acts like the brain of the EDR, connecting all the dots. When those dots come together to form a pattern of malicious activity, the result is a detection, commonly called an alert.

### What happens after detection?

When a detection is raised, it is the SOC analyst's responsibility to acknowledge the alert and prioritize it. The EDR makes prioritization easier by assigning a severity to every alert (Critical, High, Medium, Low, or Informational), and the alerts with the highest severity are investigated first. To investigate, the analyst clicks the alert and sees all the details of the detection, including executed files and processes, network connection attempts, registry modifications, and more. Using this data and their own expertise, the analyst first determines whether the alert is a false positive or a true positive. If it is a true positive, the analyst can take response actions directly from within the EDR console.

### EDR with Other Tools

As a SOC analyst, it is important to understand that although a standalone EDR provides enough information to detect and respond to threats on an endpoint, it works alongside other security solutions as part of a larger security ecosystem. A typical network includes firewalls, DLP tools, email security gateways, IAM systems, EDRs, and other solutions, each protecting a different component of the environment. To reduce effort and improve efficiency, these solutions are integrated with a SIEM, which becomes the central point of investigation for analysts.

## What is Telemetry

EDR agents collect various types of data from their endpoints and push it to the EDR console. This data is known as telemetry. Telemetry acts as the black box of an endpoint, holding everything needed for detection and investigation. Endpoints are constantly busy, and most of that activity is legitimate, which makes it hard to tell regular behavior from malicious behavior. The more data collected, the better the judgments that can be made. This is why EDR gathers detailed telemetry from endpoints. Here is a brief look at some of what it collects:

- **Process Executions and Terminations**: EDR tracks all running and idle processes, which helps identify suspicious parent-child process relationships, suspicious executables initiating a process, malware payloads, and more.
- **Network Connections**: All network connections of an endpoint are monitored, which helps identify connections to a C2 server, unusual port usage, data exfiltration, and lateral movement within the network.
- **Command Line Activity**: EDR captures commands executed in CMD, PowerShell, and similar tools, which helps identify malicious commands and obfuscated PowerShell scripts that traditional antivirus often misses.
- **File and Folder Modification**: Threat actors modify files and folders during data staging, ransomware execution, and malicious file dropping, and EDR tracks these changes.
- **Registry Modifications**: The registry is a goldmine of configuration information in a Windows system. Many registry changes occur during malicious activity, and EDR monitors most of them. 

EDR collects far more than this from an endpoint, and it applies complex logic and machine learning algorithms to assess the activity. Advanced threats keep most of their actions stealthy and often rely on legitimate utilities during execution. Individually, these actions may look harmless, but detailed telemetry reveals a different story when they are viewed together. This telemetry not only helps the EDR detect advanced threats and judge the legitimacy of activities more accurately, but also supports analysts during investigations, allowing them to understand the full chain of events, identify the root cause, and reconstruct the attack timeline.

## Detection and Response Capabilities

### Detection

Based on the telemetry received from endpoints, EDR applies several advanced detection techniques to the data. Some of these include:

- **Behavioral Detection**: Instead of only matching signatures against known threats, EDR observes the complete behavior of a file. Advanced threats craft their malware to look clean and abuse legitimate processes to carry out attacks, but EDR catches the behavior.  
  **Example**: winword.exe spawning PowerShell.exe is flagged because a Word document launching PowerShell is an unusual parent-child relationship.
- **Anomaly Detection**: Over time, EDR learns the baseline behavior of each endpoint and flags any activity that deviates from it. Malicious activity almost always pushes an endpoint away from its normal behavior, and EDR picks this up. This can occasionally produce false positives, but the full context EDR provides helps analysts judge whether an activity is legitimate.  
  **Example**: A process modifies an auto-start registry key on an endpoint where this is not normal behavior.
- **IOC Matching**: EDRs integrate closely with threat intelligence feeds. Apart from zero-day attacks, most attacks have indicators published in these feeds, and EDR flags any activity that matches a known IOC.  
  **Example**: A user downloads a file that drops an executable commonly used in a specific attack. The executable's hash is matched against the threat intelligence feed and instantly flagged.
- **MITRE ATT&CK Mapping**: Activity flagged by EDR is not just labeled malicious or suspicious. It is also mapped to the MITRE tactic and technique (attack stage) it represents, which is very helpful for analysts.  
  **Example**: If EDR flags the creation of a scheduled task, it will likely map it to Tactic: Persistence and Technique: Scheduled Task/Job.
- **Machine Learning Algorithms**: Advanced threat actors try to evade defenses as much as possible, and their activity can sometimes bypass other detection techniques. Modern EDRs use machine learning models trained on large datasets of normal and malicious behavior, which can detect complex attack patterns.  
  **Example**: In attacks where individual actions are not inherently malicious, the model recognizes the whole chain of activity as malicious. Fileless attacks and multi-stage intrusions are often caught this way.

### Response

EDR offers both automated and manual responses. Policies can be created to automatically block known malicious behaviors, while manual response gives analysts a much wider range of capabilities. Some of these are discussed below.

- **Isolate Host**: When malicious activity is detected on an endpoint, EDR can isolate that endpoint from the network. This is a very effective way to contain an attack, since most attacks start on a single endpoint and then move laterally to compromise the wider network. Isolating the infected endpoint in time can prevent this.
- **Terminate Process**: Not every incident calls for host isolation. Some hosts run core business operations, and isolating them could cause more damage than the malicious activity itself. In such cases, terminating the offending process is often enough to neutralize the threat. Analysts can terminate any process at any time, but this action should be taken carefully, since ending a legitimate process can disrupt the endpoint.
- **Quarantine**: If a malicious file lands on an endpoint, it can be quarantined, meaning it is moved to an isolated location where it cannot be executed. Analysts can then review the file and decide whether to restore or permanently delete it.
- **Remote Access**: Analysts can remotely access the shell of any endpoint. This is often used when EDR's built-in response options are not enough to handle a specific activity. Remote access gives deeper visibility into the system and allows analysts to take custom actions, run scripts, or collect the data they need from the host.
- **Artifacts Collection**: Analysts sometimes need to extract data from endpoints for detailed forensic investigation or for legal reporting. EDR lets them collect important artifacts without physically accessing the device. The most commonly collected artifacts include:
  - Memory dumps
  - Event logs
  - Contents of specific folders
  - Registry hives
 
The detection and response capabilities of EDR solutions go well beyond those of traditional endpoint protection, and modern EDRs continue to introduce more advanced detection techniques.

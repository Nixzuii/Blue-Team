# What is Splunk

Splunk is one of the leading SIEM solutions on the market. It lets users collect, analyze, and correlate network and machine logs in real time. Splunk has three main components: the Forwarder, the Indexer, and the Search Head. Together, they help us search and analyze data. Each component is explained below:

<img width="920" height="309" alt="image" src="https://github.com/user-attachments/assets/52ba34e4-3e92-4112-8c21-db97f83869f3" />

## Splunk Fordwarder

<img width="920" height="560" alt="image" src="https://github.com/user-attachments/assets/02f26933-417d-498f-bda9-036a70854401" />

The Splunk Forwarder is a lightweight agent installed on the endpoint to be monitored. Its main task is to collect data and send it to the Splunk instance. Because it uses very few resources, it has minimal impact on the endpoint's performance. Some of the key data sources are:

- **Web servers**: generating web traffic
- **Windows machines**: generating Windows Event Logs, PowerShell logs, and Sysmon data.
- **Linux hosts**: generating host-centric logs
- **Databases**: generating database connection requests, responses, and errors

The forwarder collects the data from the log sources and sends it to the Splunk Indexer. 

## Splunk Indexer

<img width="920" height="560" alt="image" src="https://github.com/user-attachments/assets/a6fb5e85-4580-4ebd-a372-69449043132d" />

The Splunk Indexer plays the central role in processing the data it receives from forwarders. It parses and normalizes the data into field-value pairs, categorizes it, and stores the results as events, which makes the processed data easy to search and analyze. Now, the data, which is normalized and stored by the indexer, can be searched by the Search Head, as explained below.


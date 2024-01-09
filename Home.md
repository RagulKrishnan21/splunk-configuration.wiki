**Steps to Install and Configure Splunk**
***

1.First of all install Splunk Enterprise on your host OS can be windows, kali Linux , Mac

2.After Installing setup with Username and Password in Splunk Enterprise

![image](https://github.com/RagulKrishnan21/splunk-configuration/assets/140303514/57ed489e-fd34-423f-9fd6-c74560e8cb5f)

3.Go into Settings and Configure the universal forwarder to send data to the Splunk Enterprise indexer by adding a new receiving port as 9997

![image](https://github.com/RagulKrishnan21/splunk-configuration/assets/140303514/50808aac-e47d-4290-9b82-e013f1b22d42)

4.Now Start Installing Universal Forwarder in the system where you usually attack in my case I have done in kali Linux

![image](https://github.com/RagulKrishnan21/splunk-configuration/assets/140303514/74f72cf4-4587-4ad8-b721-ba0c17023608)

5.Now start with accepting license and set up username and Password

![image](https://github.com/RagulKrishnan21/splunk-configuration/assets/140303514/cc3fb843-d698-4946-a6e8-f8c2febd22a4)

6.Now Configure with 2 parameters

./splunk add forward-server :9997

./splunk set deploy-poll : (This you have to enable on Universal Forwarder where host ipaddress will be of the system on which universal forwarder is downloaded and management port no. you have to specify)

![image](https://github.com/RagulKrishnan21/splunk-configuration/assets/140303514/01e5ff59-0991-4b16-afac-1d9793833316)

7.We have to write a command what to monitor

![image](https://github.com/RagulKrishnan21/splunk-configuration/assets/140303514/851022c6-ad90-41b2-befb-15b811ca56b1)

8.Now restart the splunk

![image](https://github.com/RagulKrishnan21/splunk-configuration/assets/140303514/05ca9d37-c11a-4888-a4ed-4945b7ba232f)

9.Realtime Logs on SIEM Tool:

![image](https://github.com/RagulKrishnan21/splunk-configuration/assets/140303514/3af0c4df-89d4-4bfc-b206-e088561f1519)



**Usage of SIEM Tool**

* Log Analysis
* Security Investigation
* Log Monitoring and perform Incident Response
* Customized Dashboards can be created to analysis and investigate Logs
* Analyze data through patterns in a Analytical Manner

**Components of SIEM Tool:**

* Forwarders: Collect Data from various sources and send it to Splunk Indexer
* Indexers: Store and Index the data for fast search and monitoring purpose
* Search Head: Interface for users to search, visualize, and analyze data.
* Splunk Apps/ Add-on: Plugin can be added for specific task
* Deployment Server: Manages configurations and updates across multiple Splunk Instances

**Architecture of SIEM Tool:**

* Forwarders - collect data from sources.
* Indexers - store and index the data.
* Search Heads - provide the interface for users to interact with and analyze the indexed data.

**Advantages:**

* Real-time Monitoring: Enables real-time monitoring and analysis of machine-generated data.
* Scalability: Distributed architecture allows horizontal scaling to handle increasing data volumes.
* Can add multiple Plug-ins so we can create our own customized dashboards
* Search Capabilities - Powerful search language (SPL) for complex queries and analytics.
* Large community support and numerous pre-built apps and integrations.

**Disadvantages:**

* Licensing costs can be significant for large-scale deployments.
* Setting up and maintaining Splunk in a distributed environment can be complex.
* Requires significant hardware resources, especially for large deployments.
* There should be enough knowledge to work with search queries and other apps so effectively one can resolve the security breaches

**Features:**

* Search Processing Language (SPL): Allows complex querying and analysis.
* Customized Dashboards: Enables creation of customizable visualizations and dashboards.
* Machine Learning Toolkit: Allows predictive analytics and anomaly detection.
* Data Ingestion: Supports various data sources and formats (logs, metrics, etc.).
* Security and Compliance: Provides features for securing data and meeting compliance requirements.

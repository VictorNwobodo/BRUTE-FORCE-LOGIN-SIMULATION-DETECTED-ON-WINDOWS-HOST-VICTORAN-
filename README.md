# Brute Force Detection Lab using Splunk SIEM

## Overview
This project demonstrates the detection and analysis of brute force login attempts using a locally deployed SIEM environment. A Windows system was configured to generate authentication logs, and repeated failed login attempts were simulated to mimic a real-world attack scenario. 

The logs were ingested and analyzed using Splunk to identify suspicious patterns and investigate potential security threats.

## Objectives
*   Set up a local SIEM environment using Splunk Enterprise.
*   Ingest and analyze Windows Event Logs.
*   Simulate brute force login attempts.
*   Detect failed authentication patterns using SPL (Search Processing Language).
*   Perform log investigation and visualize attack trends.

## Tools Used
*   **Splunk Enterprise (SIEM):** Log ingestion and data analysis.
*   **Windows Event Viewer:** Source of security logs.
*   **SPL (Search Processing Language):** Used for querying and visualizing data.

## Environment Setup
*   **Host Machine:** Windows System (VICTORAN)
*   **Data Source:** `WinEventLog:Security`
*   **SIEM Platform:** Splunk (Local Deployment)

## Data Source & Attack Simulation
The analysis is focused on **Windows Security Event ID 4625** (An account failed to log on).

*   **Log Source:** `WinEventLog:Security`
*   **Method:** Manual incorrect password attempts and `runas` command simulation.
*   **Number of Attempts:** ~25 events captured in the final simulation.
*   **Target Account:** `user` / `VICTORAN$`

## Detection Queries Used

### 1. Initial Log Discovery
```splunk
index=* EventCode=4625
```
*   **Purpose:** Retrieve all raw failed login events to verify data ingestion.

### 2. Aggregated Statistics
```splunk
index=* EventCode=4625 
| stats count by Account_Name, host 
| sort - count
```
*   **Purpose:** Identify which specific accounts are being targeted and the volume of attempts per host.

### 3. Time-Based Trend Analysis
```splunk
index=* EventCode=4625 
| timechart count by Account_Name
```
*   **Purpose:** Visualize the frequency of failed attempts over time to distinguish between occasional typos and concentrated brute force attacks.

## Findings & Analysis
*   **Total Events:** 25 failed login attempts detected in the simulation window.
*   **Targeted Host:** VICTORAN
*   **Attack Pattern:** A sudden spike in Event ID 4625 was observed on 2026-05-03, shifting from a baseline of 0-3 daily events to over 20 in a single hour. This concentrated volume is a primary indicator of a brute force or credential stuffing attempt.

## Screenshots

### Raw Security Logs
 <img width="1919" height="908" alt="applicationLogs" src="https://github.com/user-attachments/assets/2601bd52-3913-4924-bb44-d539610de06b" />

*Raw ingestion of Windows Event Logs showing Application and Security sources.*

### Failed Login Statistics
 <img width="1919" height="909" alt="Account_Name" src="https://github.com/user-attachments/assets/aea2bc8e-deca-40ed-bc0a-009c951cb05f" />

*Aggregated count of failed attempts grouped by Account_Name.*

### Timechart Visualization
<img width="1919" height="911" alt="timechart" src="https://github.com/user-attachments/assets/edb837e9-ed6a-46db-a0a8-b3ef47bfb069" />    <img width="1918" height="910" alt="visualization" src="https://github.com/user-attachments/assets/ff0c812b-f29f-4e7b-8382-7a0fb973156a" />


*Graphical representation showing the anomaly spike in failed login attempts.*

## Conclusion
This lab demonstrates how a SIEM like Splunk can be used to transform raw machine data into actionable security intelligence. By monitoring for specific Event IDs and using SPL to visualize trends, security analysts can quickly identify and respond to unauthorized access attempts.

## Recommendations
*   **Account Lockout Policy:** Implement GPO rules to lock accounts after 5-10 failed attempts.
*   **Alerting:** Configure Splunk alerts to notify administrators when Event ID 4625 exceeds a specific threshold (e.g., >10 attempts in 5 minutes).
*   **MFA:** Enforce Multi-Factor Authentication to mitigate the risk of successful brute force attacks.
```

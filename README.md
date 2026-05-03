# Brute Force Detection Lab using Splunk SIEM

## Overview

This project demonstrates the detection and analysis of brute force login attempts using a locally deployed SIEM environment. A Windows system was configured to generate authentication logs, and repeated failed login attempts were simulated to mimic a real-world attack scenario.

The logs were ingested and analyzed using Splunk to identify suspicious patterns and investigate potential security threats.


## Objectives

* Set up a local SIEM environment using Splunk
* Ingest and analyze Windows Event Logs
* Simulate brute force login attempts
* Detect failed authentication patterns using SPL
* Perform log investigation and analysis
* Document findings in a structured incident report


## Tools Used

* Splunk Enterprise (SIEM)
* Windows Event Logs
* SPL (Search Processing Language)

---

## Environment Setup

* Host Machine: Windows System (VICTORAN)
* Data Source: WinEventLog:Security
* SIEM Platform: Splunk (Local Deployment)


## Data Source

The analysis is based on Windows Security Event Logs:

* Log Source: WinEventLog:Security
* Event ID: 4625 (Failed Login Attempt)

Event ID 4625 indicates unsuccessful authentication attempts and is commonly used to detect brute force attacks.


## Attack Simulation

A brute force scenario was simulated by repeatedly attempting to log into the Windows system using incorrect credentials.

* Method: Manual incorrect password attempts
* Number of Attempts: 11
* Target Account: VICTORAN

This generated multiple failed login events in the system logs.

---

## Detection Queries Used

### 1. Initial Log Discovery

```spl
index=* EventCode=4625
```

Purpose: Retrieve all failed login events.


### 2. Brute Force Detection (Primary Query)

```spl
index=* EventCode=4625 
| stats count by Account_Name, host 
| sort - count
```

Purpose: Identify accounts with repeated failed login attempts.


### 3. Time-Based Analysis

```spl
index=* EventCode=4625 
| timechart count by Account_Name
```

Purpose: Analyze the frequency and pattern of failed login attempts over time.


## Findings

* Total failed login attempts detected: 11
* Targeted account: VICTORAN
* Host system: VICTORAN
* Event type: Failed authentication (Event ID 4625)

The repeated authentication failures indicate a pattern consistent with brute force login attempts.


## Screenshots

Screenshots of the analysis are available in the `/screenshots` folder:

* Raw failed login logs
* Filtered EventCode 4625 results
* Aggregated statistics (count of attempts)
* Time-based visualization


## Conclusion

This lab demonstrates the ability to detect brute force login attempts using Splunk SIEM.

Through log ingestion, filtering, and aggregation, suspicious authentication behavior was identified and analyzed effectively.


## Recommendations

Based on the observed failed authentication attempts, the following actions are recommended:

* Implement account lockout policies after multiple failed login attempts
* Enable monitoring and alerting for repeated authentication failures
* Apply rate limiting to prevent brute force login attempts
* Regularly review authentication logs for suspicious patterns
* Enforce strong password policies for user accounts

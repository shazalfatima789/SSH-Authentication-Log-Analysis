# SSH Authentication Log Analysis and Security Monitoring

A Python-based cybersecurity project that analyzes SSH authentication logs to identify suspicious login activity, detect repeated failed login attempts, and flag possible account compromise scenarios.

## Project Overview

This project demonstrates a basic SSH security monitoring system using a synthetically generated authentication log dataset. It analyzes failed and successful login attempts, identifies suspicious IP addresses, detects repeated login failures within a defined time window, and checks for successful logins following multiple failed attempts.
The project is developed in Python using Google Colab and focuses on log analysis, security alert generation, and basic validation of detection rules.

## Objectives

- Analyze SSH authentication logs.
- Identify failed and successful login attempts.
- Examine failed login activity by IP address.
- Detect repeated failed login attempts within a 10-minute window.
- Reduce duplicate alerts caused by overlapping detection windows.
- Identify possible compromise indicators when a successful login follows multiple failed attempts.
- Validate detection rules using test scenarios.

## Tools and Technologies

- Programming Language: Python
- Environment: Google Colab
- Libraries: Pandas, Matplotlib, Regular Expressions (re)
- Data Format:Log files and CSV

## Key Features

### 1. SSH Log Generation
Generated a synthetic SSH authentication log dataset containing 1,000 records, including failed and successful login attempts.

### 2. Authentication Log Analysis
Parsed authentication records to identify login statuses, timestamps, usernames, and IP addresses.

### 3. IP-Based Failure Analysis
Counted failed login attempts by IP address to identify addresses with repeated authentication failures.

### 4. Time-Based Suspicious Activity Detection
Implemented a detection rule that flags an IP address when it generates **5 or more failed login attempts within 10 minutes**.

### 5. Alert Deduplication
Applied a time-based deduplication mechanism to reduce overlapping alerts and make the results easier to interpret.

### 6. Success After Failures Detection
Checked whether a successful login occurred after 5 or more failed attempts from the same IP address within the preceding 10 minutes. Such activity is flagged as a **POSSIBLE COMPROMISE** indicator.

### 7. Validation Testing
Tested the detection rule using three scenarios:
- 5 failed attempts within 5 minutes: Alert expected.
- 4 failed attempts within 10 minutes: No alert expected.
- 5 failed attempts spread over 80 minutes: No alert expected.

All three validation tests passed.

## Project Results

The analysis of the synthetic dataset produced the following results:

| Metric | Result |
| --- | --- |
| Total log records | 1,000 |
| Failed login attempts | 535 |
| Successful login attempts | 465 |
| Suspicious alerts after deduplication | 9 |
| Possible compromise indicators | 1 |
| Validation tests passed | 3/3 |

### Possible Compromise Detection

One possible compromise indicator was identified in the synthetic dataset:

- IP Address: 192.168.1.80
- Username: root
- Failed attempts before successful login: 10
- Result: POSSIBLE COMPROMISE

This is a detection indicator based on the project's defined rule, not proof of an actual account compromise.

## Repository Files

| File | Description |
| --- | --- |
| SSH_Authentication_Log_Analysis.ipynb | Main Python analysis notebook |
| auth.log | Synthetic SSH authentication log |
| failed_login_records.csv | Extracted failed login records |
| ip_failure_summary.csv | Failed login counts by IP |
| security_alerts.csv | Detected suspicious login alerts |
| login_attempts_graph.png | Login attempts visualization |
| ip_failure_graph.png | IP-based failure visualization |
| possible_compromises.csv | Records of successful logins preceded by multiple failed login attempts, flagged as possible compromise indicators. |
| README.md | Project documentation |

## How to Run

1. Open the notebook using Google Colab.
2. Run the notebook cells in order, starting from the log generation section.
3. Review the authentication analysis and suspicious activity detection results.
4. Review the possible compromise detection and validation tests.
5. Generate the CSV reports and visualizations.

## Dataset note 

This project uses synthetically generated SSH authentication logs . The IP addresses and login events are simulated and do not represent actual users, systems, or security incidents.



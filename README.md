# Operation Dark Wire — SOC Investigation & Threat Detection

## Project Overview

A hands-on cybersecurity home lab designed to simulate SOC operations using Splunk Enterprise. This project demonstrates authentication log analysis, brute-force detection, automated security alerting, dashboard development and incident reporting.

## Tools and Technologies

- Splunk Enterprise
- Search Processing Language (SPL)
- Windows
- PowerShell
- MITRE ATT&CK Framework
- Splunk Dashboard Studio

## Project Objectives

- Configure a SIEM environment.
- Generate and ingest simulated authentication logs.
- Develop custom SPL detection queries.
- Configure and validate automated security alerts.
- Build a security monitoring dashboard.
- Document investigation findings and remediation recommendations.

## Detection Results

- Historical failed authentication events: 15
- Suspicious source IP: 192.168.1.55
- Targeted destination: 192.168.1.80
- Targeted account: admin
- Detection threshold: 5 failed attempts within 15 minutes
- Alert severity: High
- Automated alert validation: Passed
- MITRE ATT&CK: T1110 – Brute Force

## Skills Demonstrated

- SIEM administration
- Security monitoring
- Log analysis
- Detection engineering
- Threat investigation
- Automated alert configuration
- Incident response documentation
- Security evidence preservation

## Project Evidence

This repository contains the incident report, detection rule, sample authentication log, alert validation screenshot and SOC dashboard screenshots.

## Disclaimer

This project was conducted in a controlled home lab using simulated authentication events for educational and defensive cybersecurity purposes. No production systems were affected.

## Project Status

Technical implementation and detection validation completed successfully.
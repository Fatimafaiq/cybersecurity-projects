# Azure Sentinel SOC Lab

A hands-on Security Operations Center (SOC) lab built using Microsoft Azure, Log Analytics, Microsoft Sentinel, Windows Security Events, and Kusto Query Language (KQL).

The project demonstrates security telemetry collection, detection engineering, MITRE ATT&CK mapping, alert generation, incident investigation, and detection tuning in a controlled Azure environment.

## Architecture

![Azure Sentinel SOC Lab Architecture](architecture/soc-lab-architecture.png)

### Detection Pipeline

Windows VM → Windows Security Events → Azure Log Analytics → KQL Analytics Rules → Microsoft Sentinel → Alerts & Incidents → SOC Investigation

## Lab Environment

- Microsoft Azure
- Microsoft Sentinel
- Azure Log Analytics
- Windows Virtual Machine
- Microsoft Defender
- Windows Security Event Logs
- Kusto Query Language (KQL)
- MITRE ATT&CK

Monitored endpoint:

`SOC-Windows-VM`

## Detection 1: Repeated Failed Logon Attempts

The primary detection identifies repeated Windows authentication failures using Security Event ID `4625`.

The KQL rule aggregates failed authentication events into five-minute windows and triggers when three or more failures are observed.

```kusto
Event
| where EventLog == "Security"
| where EventID == 4625
| summarize FailedAttempts = count(),
            FirstAttempt = min(TimeGenerated),
            LastAttempt = max(TimeGenerated)
    by Computer, bin(TimeGenerated, 5m)
| where FailedAttempts >= 3
| project TimeGenerated, Computer, FailedAttempts, FirstAttempt, LastAttempt

### MITRE ATT&CK Mapping

- Tactic: Credential Access
- Technique: T1110 - Brute Force

The detection is mapped to MITRE ATT&CK technique T1110 because repeated authentication failures can indicate password-guessing or brute-force activity.

### Detection Result

During controlled testing, the analytics rule detected 8 failed authentication attempts against the monitored Windows VM.

![Brute Force Detection Result](evidence/01-brute-force-detection-result.png)

### Microsoft Sentinel Incident

The detection successfully generated a Microsoft Sentinel incident for investigation.

![Sentinel Brute Force Incident](evidence/02-sentinel-brute-force-incident.png)

## Detection 2: Privileged Logon Activity

The second analytics rule monitors Windows Security Event ID 4672, which records when special privileges are assigned to a new logon.

Event ID 4672 can occur during legitimate SYSTEM or administrative activity, so the event alone does not prove malicious privilege escalation.

### KQL Detection

Event
| where EventLog == "Security"
| where EventID == 4672
| project TimeGenerated, Computer, EventID, RenderedDescription

### Investigation

The generated alert was investigated in Microsoft Sentinel. The event was associated with:

- Account: NT AUTHORITY\SYSTEM
- Security ID: S-1-5-18
- Logon ID: 0x3E7

The observed privileges were consistent with expected Windows SYSTEM activity. No evidence from this event alone indicated malicious privilege escalation.

### Classification

Benign / Expected Administrative Activity

## SOC Investigation and Triage

The generated incidents were reviewed in Microsoft Sentinel to validate the detection logic and investigate the associated Windows security events.

For the repeated failed logon detection, the alert contained 8 failed authentication attempts against SOC-Windows-VM within the detection window.

The authentication failures were intentionally generated using invalid test credentials in the controlled lab environment. No successful unauthorized authentication was identified.

Classification: Benign / Authorized Security Testing

## Detection Tuning

During testing, multiple incidents were generated from repeated executions of the analytics rule.

The rule was tuned by:

- Mapping the Host entity to the Computer field
- Enabling alert grouping
- Grouping alerts when matching entities are detected
- Using a 5-hour grouping window
- Maintaining a threshold of 3 or more failed logon attempts within a 5-minute interval

These changes reduce duplicate incidents while preserving visibility into repeated authentication failures.

## Skills Demonstrated

- Microsoft Sentinel SIEM configuration and monitoring
- Azure Log Analytics workspace integration
- Windows Security Event analysis
- Kusto Query Language (KQL)
- Custom analytics rule development
- Threshold-based detection engineering
- Microsoft Sentinel incident investigation and triage
- MITRE ATT&CK mapping
- Host entity mapping
- Alert and incident grouping
- Detection rule tuning and false-positive analysis
- SOC documentation and evidence collection

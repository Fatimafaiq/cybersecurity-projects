# Incident Investigation - Repeated Failed Logon Attempts

## Alert
Repeated Failed Logon Attempts - Windows VM

## Severity
Medium

## Detection
Windows Security Event ID 4625

## MITRE ATT&CK
- Tactic: Credential Access
- Technique: T1110 - Brute Force

## Affected Host
SOC-Windows-VM

## Evidence
Microsoft Sentinel detected 8 failed authentication attempts within the configured detection window.

The analytics rule used KQL to aggregate Event ID 4625 events and trigger when at least 3 failed attempts occurred within a 5-minute interval.

## Investigation

The authentication failures were reviewed in Microsoft Sentinel.

The activity was intentionally generated in the controlled SOC lab using invalid test credentials to validate the detection pipeline.

No successful unauthorized authentication was identified.

## Classification
Benign / Authorized Security Testing

## Outcome
The incident demonstrated successful:

- Windows security-event collection
- Log Analytics ingestion
- KQL-based detection
- Threshold-based alerting
- MITRE ATT&CK mapping
- Microsoft Sentinel incident generation
- SOC alert investigation and triage

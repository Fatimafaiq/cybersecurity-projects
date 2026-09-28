# SOC Lab Evidence

This directory contains screenshots demonstrating the Microsoft Sentinel detection and investigation workflow.

## Evidence

1. Windows security telemetry ingested into Log Analytics
2. KQL query detecting Windows Event ID 4625
3. Repeated failed-logon analytics rule
4. MITRE ATT&CK T1110 - Brute Force mapping
5. Microsoft Sentinel generated incident
6. Detection result showing 8 failed authentication attempts
7. Incident investigation and resolution
8. Host entity mapping
9. Alert grouping configuration

## Detection Flow

Windows VM → Windows Security Events → Log Analytics → KQL Detection → Microsoft Sentinel Analytics Rule → Alert → Incident → SOC Investigation

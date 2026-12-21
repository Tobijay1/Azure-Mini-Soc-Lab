# Failed Authentication Investigation

## 1. Executive Summary

As part of my Azure Mini SOC Lab, I investigated Windows security events collected from a virtual machine using Microsoft Sentinel, Azure Log Analytics and Kusto Query Language (KQL).

The investigation identified three failed authentication events associated with the same user account and Windows endpoint within approximately 30 seconds.

## 2. Investigation Objectives

- Identify failed authentication attempts.
- Analyse Windows security event logs.
- Identify potentially suspicious authentication patterns.
- Assess possible security risks.
- Recommend further investigation and mitigation measures.

## 3. Tools and Technologies

- Microsoft Azure
- Microsoft Sentinel
- Azure Log Analytics
- Azure Monitor Agent (AMA)
- Kusto Query Language (KQL)
- Windows Security Event Logs

## 4. Investigation Methodology

I queried the SecurityEvent table within Azure Log Analytics to identify Windows Event ID 4625, which represents a failed logon attempt.

```kusto
SecurityEvent
| where EventID == 4625
```

## 5. Investigation Findings

| Indicator | Observation |
|---|---|
| Event ID | 4625 |
| Event type | Failed authentication |
| Target account | azureuser |
| Computer | vm-mini-soc |
| Failed attempts | 3 |
| Event source | Microsoft-Windows-Security-Auditing |
| Observation period | Approximately 30 seconds |

### Event Timeline (UTC)

| Time | Activity |
|---|---|
| 03:06:39 | First failed logon |
| 03:06:54 | Second failed logon |
| 03:07:10 | Third failed logon |

### Supporting Evidence

![Failed Authentication Events](../screenshots/10-failed-login-analysis.png)

## 6. Security Assessment

The repeated authentication failures within a short period represent a pattern that warrants further investigation.

Possible explanations include:

- Incorrect password entries.
- Misconfigured authentication credentials.
- Unauthorised authentication attempts.
- Password guessing or brute-force activity.

The available evidence is insufficient to confirm malicious activity or account compromise.

## 7. Recommended Further Investigation

In a live SOC environment, I would:

- Identify the source IP address.
- Examine the Windows logon type.
- Review authentication failure reasons.
- Investigate successful logons following the failures.
- Review historical authentication behaviour.
- Assess the privileges of the affected account.
- Correlate authentication events with other endpoint and network activity.

Additional proposed KQL queries are available in the [queries directory](../queries).

These additional queries were not executed in the original lab.

## 8. Recommended Mitigation Measures

Depending on the outcome of further investigation:

- Enforce strong password policies.
- Implement multi-factor authentication where supported.
- Configure appropriate account lockout policies.
- Restrict unnecessary remote access.
- Configure monitoring rules for repeated authentication failures.
- Escalate confirmed suspicious activity through the incident response process.

## 9. Investigation Conclusion

The investigation successfully demonstrated the collection, retrieval and analysis of Windows authentication events within a centralised cloud monitoring environment.

Three failed authentication events were identified. However, the available evidence did not establish whether the activity was malicious.

Investigation status: Lab analysis completed.

Security verdict: Inconclusive.

## 10. Investigation Limitations

This investigation was conducted within a controlled lab environment using a limited dataset of Windows security events.

The available evidence was sufficient to identify repeated authentication failures but insufficient to establish the source, intent or potential impact of the activity.

Further analysis of source IP addresses, logon types, authentication history and endpoint activity would be required to determine whether the events represented malicious or legitimate activity.

Additional proposed KQL queries were developed to support further investigation but were not validated within the original lab.


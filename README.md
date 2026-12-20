# Azure Mini SOC Lab

## Project Overview

This project demonstrates the implementation of a cloud-based Security Operations Centre (SOC) lab using Microsoft Azure and Microsoft Sentinel.

The objective was to develop practical experience in security monitoring, cloud infrastructure, security log collection and authentication event analysis using Kusto Query Language (KQL).

## Project Objectives

- Build a cloud-based cybersecurity lab.
- Configure Microsoft Sentinel as a SIEM solution.
- Collect Windows security events using Azure Monitor Agent.
- Analyse failed authentication attempts using KQL.
- Develop practical security monitoring and investigation skills.

## Tools and Technologies

- Microsoft Azure
- Microsoft Sentinel
- Azure Log Analytics
- Azure Monitor Agent (AMA)
- Azure Bastion
- Windows Virtual Machine
- Virtual Network (VNet)
- Network Security Group (NSG)
- Data Collection Rules (DCR)
- Kusto Query Language (KQL)

## Project Implementation

### 1. Azure Infrastructure Deployment

### 2. Windows Virtual Machine Configuration

### 3. Log Analytics Workspace Deployment

### 4. Microsoft Sentinel Configuration

### 5. Windows Security Event Collection

### 6. Security Log Analysis Using KQL

## Investigation Findings

Three failed authentication events (Windows Event ID 4625) were identified within the selected query time range.

The results demonstrated successful ingestion of Windows security events into the Log Analytics workspace and the ability to retrieve relevant authentication events using KQL.

## Skills Demonstrated

- Cloud security fundamentals
- SIEM configuration
- Security event monitoring
- Windows security log analysis
- KQL querying
- Cloud networking
- Technical troubleshooting
- Security investigation

## Resource Cleanup

Following completion of the lab, the Azure resource group was deleted to prevent unnecessary ongoing cloud infrastructure costs.

## Lessons Learned

This project provided hands-on experience in configuring a cloud-based security monitoring environment and understanding how security events are collected, centralised and analysed within a SOC environment.

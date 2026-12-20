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

## SOC Architecture

The following diagram illustrates the logical architecture of the Azure Mini SOC Lab, including remote access, security event collection, centralised logging and security monitoring.

## SOC Architecture

The following diagram illustrates the architecture of the Azure Mini SOC Lab, including remote access, security event collection and centralised security monitoring.

```mermaid
flowchart TD
    A[SOC Analyst] -->|Remote Access| B[Azure Bastion]

    subgraph Network[Azure Virtual Network]
        C[Windows Virtual Machine]
        N[Network Security Group]
        N -.->|Traffic Control| C
    end

    B --> C
    C -->|Windows Security Events| D[Azure Monitor Agent]
    E[Data Collection Rule - AllEvents] -.->|Collection Configuration| D
    D -->|Log Ingestion| F[Log Analytics Workspace]
    F --> G[Microsoft Sentinel]
    A -->|KQL Queries| F
    G -->|Security Monitoring| A
```

## Project Implementation

### 1. Azure Infrastructure Deployment

I created a dedicated resource group named `mini-soc` in the East US 2 region to centrally organise and manage the Azure resources required for the SOC lab.

#### Resource Group Creation

The resource group provided a centralised approach to resource management and simplified the deployment and removal of the lab infrastructure.

![Resource Group](screenshots/01-resource-group.png)

#### Virtual Network Configuration

I deployed a virtual network named `vnet-mini-soc` to provide the networking environment required for the virtual machine and associated resources.

![Virtual Network](screenshots/02-virtual-network.png)

### 2. Windows Virtual Machine Configuration

I deployed a Windows virtual machine named `vm-mini-soc` to act as the monitored endpoint within the SOC environment.

The deployment included the following networking components:

- Network Interface Card (NIC)
- Network Security Group (NSG)
- Public IP address resource
- Virtual Network (VNet)

![VM Infrastructure](screenshots/03-vm-infrastructure.png)

The virtual machine was successfully deployed within the dedicated resource group.

![VM Deployment](screenshots/04-vm-deployment.png)

#### Secure Remote Access

I accessed the Windows virtual machine using Azure Bastion, which supports secure remote access without requiring direct exposure of RDP ports to the internet.

![Azure Bastion](screenshots/09-azure-bastion.png)

### 3. Log Analytics Workspace Deployment

I deployed an Azure Log Analytics workspace named `Law-mini-soc` to provide a centralised platform for storing, querying and analysing security event logs.

![Log Analytics Workspace](screenshots/05-log-analytics.png)

### 4. Microsoft Sentinel Configuration

I integrated Microsoft Sentinel with the Log Analytics workspace to establish a cloud-based Security Information and Event Management (SIEM) environment.

![Microsoft Sentinel](screenshots/06-sentinel-configuration.png)

### 5. Windows Security Event Collection

I configured the Windows Security Events via Azure Monitor Agent (AMA) data connector to collect security events from the Windows virtual machine.

#### Data Collection Rule

I created a Data Collection Rule named `collect-security-events` to define the collection of Windows security events.

![Data Collection Rule](screenshots/07-data-collection-rule.png)

The data connector was successfully configured with the `AllEvents` filter and displayed a connected status.

![Connected Data Connector](screenshots/08-connected-data-connector.png)

### 6. Security Log Analysis Using KQL

I used Kusto Query Language (KQL) to query the `SecurityEvent` table within the Log Analytics workspace and identify failed authentication attempts.

Windows Event ID 4625 represents a failed logon attempt.

The following query filters security events to identify failed logons:

```kusto
SecurityEvent
| where EventID == 4625
```

The query results showed three failed authentication events associated with the Windows virtual machine.

![Failed Login Analysis](screenshots/10-failed-login-analysis.png)

This demonstrated successful security log ingestion and the ability to retrieve and analyse relevant authentication events within a centralised monitoring environment.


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

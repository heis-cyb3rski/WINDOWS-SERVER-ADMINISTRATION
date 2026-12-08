# Enterprise Windows Server Backup, Disaster Recovery, and Monitoring Implementation

## 1. Project Overview

This project demonstrates the implementation of an enterprise-style backup, disaster recovery validation, and monitoring solution using Microsoft Windows Server 2025.

The project was designed around a medium-sized organization with approximately 50 employees that requires a reliable approach to protecting business-critical information, maintaining recoverable backup versions, and monitoring server infrastructure.

The implementation was carried out in a virtualized Hyper-V lab environment using a Windows Server 2025 virtual machine configured as an Active Directory Domain Controller.

The project covers dedicated backup storage preparation, Windows Server Backup installation, business data protection, System State backup, PowerShell automation, scheduled backup configuration, file recovery testing, disaster recovery validation, and server monitoring.

## 2. Project Objectives

- Prepare dedicated virtual storage for server backups.
- Install and configure Windows Server Backup.
- Create and protect sample organizational business data.
- Perform business data and System State backups.
- Verify available backup versions.
- Develop a PowerShell script for backup automation.
- Configure automated execution through Task Scheduler.
- Perform a file recovery test using an alternate recovery location.
- Validate the availability of disaster recovery backup points.
- Monitor server performance and system events.

## 3. Lab Environment

| Component | Configuration |
|---|---|
| Virtualization Platform | Microsoft Hyper-V |
| Operating System | Windows Server 2025 |
| Server Role | Active Directory Domain Controller |
| Physical Host RAM | 16 GB |
| Backup Storage | Dedicated virtual hard disk |
| Backup Drive Letter | E: |
| Backup Volume Label | SERVER_BACKUP |
| Backup Solution | Windows Server Backup |
| Automation | PowerShell |
| Scheduling | Windows Task Scheduler |
| Performance Monitoring | Performance Monitor |
| Event Monitoring | Event Viewer |

## 4. Technologies Used

- Microsoft Windows Server 2025
- Microsoft Hyper-V
- Windows Server Backup
- PowerShell
- Windows Task Scheduler
- Performance Monitor
- Event Viewer

---

# 5. Project Implementation

## Stage 1: Lab Environment and Storage Preparation

The first stage involved assessing the existing Windows Server environment and preparing dedicated backup storage.

The Windows Server virtual machine was hosted on Microsoft Hyper-V. A separate virtual hard disk was created specifically for backup storage.

The virtual disk was attached to the server, initialized, partitioned, and formatted. The resulting volume was assigned drive letter E: and labelled SERVER_BACKUP.

This provided a dedicated storage destination for backup operations.

### Implementation activities

- Identified the Windows Server environment.
- Assessed existing storage resources.
- Reviewed Hyper-V memory configuration.
- Reviewed Hyper-V virtual disk configuration.
- Created a dedicated backup virtual disk.
- Attached the virtual disk to the server.
- Initialized the disk.
- Created and formatted the backup volume.
- Assigned drive letter E:.
- Verified backup storage availability.

### Evidence

Screenshots 01–10.

## Stage 2: Windows Server Backup Installation and Configuration

After preparing the backup storage, the Windows Server Backup feature was installed through Server Manager.

The installation was verified, and the Windows Server Backup management console was opened.

This provided the administrative interface required to configure and manage backup operations.

### Implementation activities

- Selected the Windows Server Backup feature.
- Installed the backup feature.
- Verified successful installation.
- Opened the Windows Server Backup console.
- Prepared the environment for backup configuration.

### Evidence

Screenshots 11–16.

## Stage 3: Business Data and System State Backup

This stage focused on protecting organizational data and critical Windows Server configuration information.

Sample business data was created to represent different departments within the organization.

The sample directory structure included:

- Human Resources
- Finance
- Operations
- Information Technology

A Backup Once operation was configured to protect the CompanyData directory.

The backup operation was completed, and the resulting backup version was verified using Windows Server Backup command-line tools.

A separate System State backup was also performed to protect critical server configuration components associated with the Domain Controller.

Backup versions and available storage capacity were subsequently reviewed.

### Implementation activities

- Created sample organizational business data.
- Configured a one-time business data backup.
- Executed the backup operation.
- Verified successful business data backup completion.
- Performed a Windows Server System State backup.
- Verified registered backup versions.
- Reviewed available backup storage capacity.

### Evidence

Screenshots 15–23.

## Stage 4: PowerShell Backup Automation and Task Scheduling

To reduce manual administration, a PowerShell script was developed to automate backup operations.

The script was designed to:

- Back up the CompanyData directory.
- Perform a System State backup.
- Record execution activity in a log file.
- Provide basic error reporting.

The script was saved in:

`C:\BackupScripts\AutomatedBackup.ps1`

PowerShell syntax validation was performed to identify scripting errors before execution.

The script was subsequently initiated to demonstrate the automation process.

Windows Task Scheduler was then configured with a task named:

`Enterprise Automated Backup`

The task was configured to execute the PowerShell script automatically on a weekly schedule.

The task configuration, execution settings, and launch were verified.

### Implementation activities

- Created the backup automation directory.
- Developed the PowerShell backup script.
- Configured the backup destination.
- Implemented logging and basic error handling.
- Validated script syntax.
- Initiated a backup script execution.
- Created a scheduled task.
- Configured the weekly execution trigger.
- Configured execution privileges and task settings.
- Verified the scheduled task configuration.
- Initiated and verified task launch.

### Evidence

Screenshots 24–31.

**Implementation note:** The scheduled task was configured and its launch was verified. A complete successful scheduled execution was not independently confirmed during this lab.

## Stage 5: File Recovery and Disaster Recovery Validation

This stage focused on demonstrating the recoverability of previously backed-up business information.

Using the Windows Server Backup Recovery Wizard, a sample business file was selected from an existing backup version.

Rather than overwriting the original file, the recovery operation was configured to restore the selected file to an alternate location:

`C:\RecoveryTest`

The recovery operation completed successfully, and the recovered file was verified in the alternate destination.

Available backup versions were also reviewed to establish that previously completed recovery points remained registered on the backup storage volume.

### Implementation activities

- Identified the original business file.
- Opened the Windows Server Backup Recovery Wizard.
- Selected an available backup version.
- Selected the business file for recovery.
- Configured an alternate recovery destination.
- Completed the recovery operation.
- Verified the recovered file.
- Reviewed available disaster recovery backup versions.

### Evidence

Screenshots 32–35.

**Scope note:** This project demonstrated file-level recovery and verification of available backup versions. A complete bare-metal or full Domain Controller restoration was not performed.

## Stage 6: Server Performance and Event Monitoring

The final technical implementation stage involved configuring Windows Server monitoring tools.

Performance Monitor was used to observe important server performance indicators.

The following performance counters were added:

- Processor: % Processor Time
- Memory: Available MBytes
- PhysicalDisk: % Disk Time

Event Viewer was also used to review recorded system and application events.

The System and Application logs were examined to demonstrate how administrators can monitor server activities, identify warnings, and investigate potential errors.

### Implementation activities

- Opened Performance Monitor.
- Added processor performance monitoring.
- Added available memory monitoring.
- Added physical disk activity monitoring.
- Opened Event Viewer.
- Reviewed Windows System logs.
- Reviewed Windows Application logs.

### Evidence

Screenshots 36–38.

---

# 6. Project Validation and Results

| Implementation Area | Result |
|---|---|
| Hyper-V lab environment assessment | Completed |
| Dedicated backup virtual disk creation | Completed |
| Backup disk initialization and formatting | Completed |
| Windows Server Backup installation | Completed |
| Business data backup | Successful |
| System State backup | Performed and verified |
| Backup version verification | Completed |
| PowerShell backup script development | Completed |
| PowerShell syntax validation | Passed |
| Backup script execution | Initiated |
| Task Scheduler configuration | Completed |
| Scheduled task launch verification | Completed |
| File recovery to alternate location | Successful |
| Recovered file verification | Successful |
| Disaster recovery backup version verification | Completed |
| Performance Monitor configuration | Completed |
| Event Viewer monitoring | Completed |

## 7. Project Limitations

The following limitations should be considered when interpreting the results:

- The project was implemented in a virtualized lab environment rather than a production infrastructure.
- The scheduled backup task was configured and launched, but a complete successful scheduled execution was not independently verified.
- A full bare-metal or complete Domain Controller disaster recovery operation was outside the scope of the implementation.
- The disaster recovery validation focused on confirming available backup versions rather than performing a complete server restoration.

## 8. Skills Demonstrated

- Windows Server Administration
- Hyper-V Virtualization
- Virtual Disk Management
- Windows Server Backup Configuration
- Business Data Protection
- System State Backup
- PowerShell Scripting
- Task Scheduler Administration
- Backup Verification
- File Recovery and Restoration
- Disaster Recovery Planning
- Performance Monitoring
- Windows Event Log Analysis
- Technical Documentation

## 9. Conclusion

This project demonstrates the practical implementation of a Windows Server backup, recovery, and monitoring solution.

Through dedicated backup storage preparation, business data protection, System State backup, PowerShell automation, scheduled task configuration, file recovery testing, and server monitoring, the project establishes a foundation for protecting business-critical information and supporting infrastructure availability.

The implementation also demonstrates the importance of verifying backup versions and testing recovery procedures rather than assuming that a configured backup process guarantees successful recovery.

**Project:** Enterprise Windows Server Backup, Disaster Recovery, and Monitoring Implementation

**Operating System:** Windows Server 2025

**Virtualization Platform:** Microsoft Hyper-V

# SOC PowerShell Process Detection

## Objective

Monitor PowerShell activity and command execution using Sysmon Event ID 1 logs.

## Tools Used

- Windows 11 Virtual Machine
- Sysmon
- Event Viewer
- PowerShell

## Steps Performed

1. Opened PowerShell.
2. Executed commands such as hostname and ipconfig.
3. Monitored Sysmon Operational logs.
4. Verified Event ID 1 process creation events.

## Findings

- Sysmon detected PowerShell execution.
- Sysmon recorded hostname.exe process creation.
- Sysmon recorded ipconfig.exe process creation.
- Event ID 1 successfully captured command execution activity.

## Screenshots

- powershell-parent-process.png
- hostname-process-creation.png

## Conclusion

Sysmon successfully detected PowerShell-related process activity and generated Event ID 1 logs for investigation and monitoring.
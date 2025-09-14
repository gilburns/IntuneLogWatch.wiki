# IntuneLogWatch

**A macOS application for analyzing Microsoft Intune logs with human-readable insights**

![IntuneLogWatch App Icon](images/app-icon.png)
---

## Overview

IntuneLogWatch is a specialized macOS tool designed for IT administrators to analyze Microsoft Intune macOS logs. It transforms complex log files into an easy-to-understand interface, making it simple to track policy deployments, troubleshoot sync issues, and understand device management activities.

![Main Interface Screenshot](images/main-interface.png)

---

## Key Features

### 📊 **Three-Pane Analysis Interface**
- **Left Pane**: Sync events with status indicators and timing
- **Center Pane**: Policies executed during each sync
- **Right Pane**: Detailed log entries and timeline view

![Three Pane Interface](images/three-pane-interface.png)

### 🔍 **Smart Log Analysis**
- Automatically correlates events by Policy ID (GUID)
- Shows Started/Completed/Duration
- Click the clipboard icon to copy the GUID to search in the Intune console

![Policy Details View](images/policy-details.png)

### 📋 **Policy Information Bubbles**
Visual indicators for quick identification:
- **App Type**: PKG or DMG installations
- **Script Type**: SCRIPT or ATTR
- **Intent**: Required, Available, or Uninstall
- **Context**: Root or User execution for scripts

![Policy Bubbles](images/policy-bubbles.png)

### 📱 **App Icon Integration**
- Displays actual app icons for installed applications
- Automatically retrieves icons from the system
- Fallback icons for system policies and scripts

![App Icons Display](images/app-icons.png)

---

## Installation

### System Requirements
- **macOS 13.0** or later
- Device enrolled in **Microsoft Intune** (for local log analysis)

### Download Options
1. **GitHub Releases**: Download the latest `.dmg` file from [Releases](../releases)
2. **Direct Install**: Drag IntuneLogWatch.app to Applications folder
![Installation Process](images/installation.png)
---

## Getting Started

### Automatic Local Log Loading
When you first launch IntuneLogWatch, it automatically:
1. Detects your device's Intune enrollment status
2. Loads logs from `/Library/Logs/Microsoft/Intune`
3. Combines multiple rollover files chronologically
4. Displays analysis results immediately
![Auto Loading Process](images/auto-loading.png)
### Opening External Log Files
For analyzing logs from other devices:
1. Click **"Open Log File..."** button or use `⌘O`
2. Select Intune log files (`.log` format)
3. Supports both individual files and support collections

![File Selection Dialog](images/file-dialog.png)

---

## Understanding the Interface

### Sync Events (Left Pane)
Each sync event shows:
- **Status Icon**: Success, failure, warning, or in-progress
- **Policy Count**: Total policies in the sync
- **Duration**: How long the sync took
- **Error Indicators**: Failed or warning policy counts

![Sync Events List](images/sync-events.png)

### Policy List (Center Pane)
Policy details include:
- **App Icons**: Visual identification
- **Policy Names**: Application or script names
- **Status Badges**: Success, failure, warning states
- **Type Indicators**: App vs. Script policies

![Policy List View](images/policy-list.png)

### Log Details (Right Pane)
Detailed view options:
- **Timeline View**: Chronological log entries with visual timeline
- **Raw Logs View**: Original log format for technical analysis

![Log Details Views](images/log-details.png)

### Error Information (Log Details Pane)
Detailed view options:
- **Highlighted Error Info**: If errors are detected in a policy, they will be highlighted.
- **Clickable Error Info**: Clicking the Info symbol will reveal the details and provide recommendations 

![Log Details Views](images/app-error-info.png)
---

## Side-by-Side Comparison

### Multi-Tab or Multi-Window Support
- Open multiple log files simultaneously
- Each tab shows the log source (filename or "Local Intune Logs")
- Compare sync behaviors across different devices or time periods

![Multi Tab Comparison](images/multi-tab.png)

### Use Cases for Comparison
- **Before/After**: Compare logs before and after policy changes
- **Device Differences**: Analyze why policies behave differently on various devices
- **Time Analysis**: Track how sync patterns change over time

---

## Copy and Export Features

### Policy ID Copying
- Click the copy icon next to any Policy ID
- Instantly copies the GUID to clipboard
- Useful for correlation with Intune admin portal
- Option+Click will copy the Graph Explorer URL for use in the portal or scripts
- Control+Click will provide an Intune Portal URL to edit or view the object

![Copy Policy ID](images/copy-policy-id.png)

### Log Entry Details
- Double-click any log entry for full details
- View complete multi-line log messages
- Copy specific log entries for support tickets

![Log Entry Details Modal](images/log-details-modal.png)

---

## Troubleshooting

### Device Not Enrolled
If you see "This device does not appear to be enrolled in Microsoft Intune":
- Verify Intune enrollment in **System Preferences > Profiles**
- Check if Intune Company Portal is installed
- Contact your IT administrator for enrollment assistance

![Enrollment Warning](images/enrollment-warning.png)

### No Log Files Found
When local logs aren't available:
- Device may not have synced yet (wait 8-24 hours after enrollment)
- Use **"Reload Local Logs"** button to refresh
- Try opening external log files from other devices

### Invalid Log File Format
IntuneLogWatch validates log files and shows clear error messages for:
- Non-Intune log files
- Corrupted or incomplete logs
- Files missing required Intune components

![Invalid Log Warning](images/invalid-log-warning.png)

---

## FAQs

### Why can't I see the Line of Business app deployments in these logs?
Line of Business (LOB) applications are delivered via MDM commands, and not via the Intune Daemon. To find information about those deployments, review the system logs or the installer logs.

---

## Support and Feedback

### Getting Help
- **Issues**: Report bugs or request features on [GitHub Issues](../issues)
- **Documentation**: Check this wiki for detailed guidance

### Log Collection for Support
When reporting issues, include:
1. macOS version
2. Intune enrollment status
3. Screenshots of error messages
4. Sample log files (sanitized of sensitive data)

---

## Tips for IT Administrators

### Best Practices
- **Regular Monitoring**: Check sync events weekly for failed policies
- **Policy Correlation**: Use Policy IDs to match issues with Intune admin portal
- **Historical Analysis**: Keep log archives for trend analysis
- **Support Tickets**: Include Policy IDs and timestamps in support requests

### Common Analysis Patterns
- **Failed Installations**: Look for error messages in policy details
- **Sync Timing**: Monitor duration trends to identify performance issues
- **Policy Dependencies**: Track which policies consistently fail together

![Analysis Tips](images/analysis-tips.png)

---

## Privacy and Security

### Data Handling
- **Local Processing**: All analysis happens on your device
- **No Cloud Upload**: Logs never leave your machine
- **Read-Only Access**: App only reads existing log files
- **Secure Storage**: No sensitive data is permanently stored

### Log File Security
- Always sanitize logs before sharing
- Remove sensitive URLs, usernames, or internal server names
- Use IntuneLogWatch's copy functions to extract specific entries only

---

*IntuneLogWatch - Making Intune logs human-readable*

![Footer Logo](images/footer-logo.png)
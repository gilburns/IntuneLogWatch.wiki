# Installation and Setup

**Getting IntuneLogWatch installed and running on your macOS device**

---

## System Requirements

- **macOS 14.5** or later
- Device enrolled in **Microsoft Intune** (for local log analysis)

---

## Download Options

### GitHub Releases
1. Visit the [IntuneLogWatch Releases](../releases) page
2. Download the latest `.dmg` file
3. Open the downloaded `.dmg` file

### Installation Process
1. **Mount the DMG**: Double-click the downloaded `.dmg` file
2. **Drag to Applications**: Drag IntuneLogWatch.app to the Applications folder
3. **Launch**: Open IntuneLogWatch from Applications or Spotlight

![Installation Process](images/installation.png)

---

## Getting Started

### First Launch

When you first launch IntuneLogWatch, it automatically:

1. **Detects Enrollment**: Checks your device's Intune enrollment status
2. **Loads Local Logs**: Finds logs in `/Library/Logs/Microsoft/Intune`
3. **Combines Files**: Merges multiple rollover files chronologically
4. **Displays Results**: Shows analysis immediately in the three-pane interface

![Auto Loading Process](images/auto-loading.png)

### Device Enrollment Verification

If you see **"This device does not appear to be enrolled in Microsoft Intune"**:

- Verify Intune enrollment in **System Preferences > Profiles**
- Check if Intune Company Portal is installed and signed in
- Contact your IT administrator for enrollment assistance

![Enrollment Warning](images/enrollment-warning.png)

---

## Opening External Log Files

For analyzing logs from other devices or support collections:

### File Selection
1. Click **"Open Log File..."** button or use `⌘O`
2. Navigate to your log files location
3. Select Intune log files (`.log` format)
4. Click **Open**

![File Selection Dialog](images/file-dialog.png)

### Supported File Types
- **Individual Log Files**: Single `.log` files from Intune
- **Support Collections**: Multiple log files from device support collections
- **Archived Logs**: Historical log files from backup or collection

### File Validation

IntuneLogWatch validates log files and shows clear error messages for:
- Non-Intune log files
- Corrupted or incomplete logs
- Files missing required Intune components

![Invalid Log Warning](images/invalid-log-warning.png)

---

## Troubleshooting Installation

### No Log Files Found

When local logs aren't available:
- Device may not have synced yet (wait 8-24 hours after enrollment)
- Use **"Reload Local Logs"** button to refresh
- Try opening external log files from other devices

### Permission Issues

If IntuneLogWatch cannot access log files:
- Ensure the app has **Full Disk Access** in System Preferences > Security & Privacy
- Restart the application after granting permissions
- Contact your system administrator if corporate policies restrict access

### App Won't Launch

If IntuneLogWatch fails to start:
- Check that you're running **macOS 13.0 or later**
- Try moving the app out of Applications and back in
- Restart your Mac and try again
- Check Console.app for error messages related to IntuneLogWatch

---

## Next Steps

Once installed and running:

1. **Explore the Interface**: See [Interface Guide](Interface-Guide) to understand the three-pane layout
2. **Learn the Features**: Check [Features & Analysis](Features-and-Analysis) for advanced capabilities
3. **Get Help**: Visit [Troubleshooting](Troubleshooting) for common issues and solutions

---

## Navigation

- **← Back to [Home](Home)**
- **Next: [Interface Guide](Interface-Guide) →**

---

*Need help? Check our [Troubleshooting](Troubleshooting) guide or report issues on [GitHub](../issues).*
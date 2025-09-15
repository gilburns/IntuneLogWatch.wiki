# Troubleshooting

**Common issues, solutions, and tips for IT administrators**

---

## Device Enrollment Issues

### Device Not Enrolled Message

If you see **"This device does not appear to be enrolled in Microsoft Intune"**:

![Enrollment Warning](images/enrollment-warning.png)

#### Verification Steps
1. **Check System Preferences**
   - Open **System Preferences > Profiles**
   - Look for Microsoft Intune profiles
   - Verify profiles are installed and valid

2. **Company Portal Status**
   - Ensure Intune Company Portal is installed
   - Check that user is signed in to Company Portal
   - Verify Company Portal shows device as compliant

3. **Administrator Contact**
   - Contact IT administrator for enrollment verification
   - Provide device serial number and user information
   - Request re-enrollment if necessary

#### Common Causes
- Device was recently wiped or reset
- Corporate policies changed requiring re-enrollment
- User account changes or license modifications
- Intune tenant configuration changes

---

## Log File Issues

### No Log Files Found

When local logs aren't available:

#### Immediate Solutions
- **Wait for Sync**: Device may not have synced yet (wait 8-24 hours after enrollment)
- **Manual Refresh**: Use **"Reload Local Logs"** button to refresh
- **Force Sync**: Trigger sync from Company Portal app
- **External Files**: Try opening log files from other devices or support collections

#### Investigation Steps
1. **Check Log Directory**
   ```bash
   ls -la /Library/Logs/Microsoft/Intune/
   ```

2. **Verify Permissions**
   - Ensure IntuneLogWatch has **Full Disk Access**
   - Go to **System Preferences > Security & Privacy > Privacy > Full Disk Access**
   - Add IntuneLogWatch.app if not present

3. **Manual Sync Trigger**
   - Open Company Portal
   - Go to device information
   - Click "Check settings" or sync button

### Invalid Log File Format

When opening external log files, you may encounter validation errors:

![Invalid Log Warning](images/invalid-log-warning.png)

#### Supported Formats
- **Intune Log Files**: Files with Intune-specific log patterns
- **Support Collections**: Logs extracted from macOS support collections
- **Chronological Files**: Log files with timestamp patterns

#### Common Issues
- **Wrong File Type**: Ensure you're opening Intune logs, not other system logs
- **Corrupted Files**: File may be incomplete or damaged during transfer
- **Encoding Issues**: Log files with incorrect text encoding
- **Partial Files**: Truncated files missing required headers or footers

---

## Application Issues

### App Won't Launch

#### System Requirements Check
- Verify **macOS 13.0 or later**
- Check available disk space (minimum 100MB free)
- Ensure processor compatibility (Intel or Apple Silicon)

#### Resolution Steps
1. **Restart Application**
   - Quit IntuneLogWatch completely
   - Wait 10 seconds
   - Relaunch from Applications folder

2. **Reset Installation**
   - Move IntuneLogWatch.app to Trash
   - Empty Trash
   - Re-download and install from GitHub releases

3. **Check Console Logs**
   - Open Console.app
   - Filter for "IntuneLogWatch"
   - Look for error messages during launch

### Performance Issues

#### Slow Log Loading
- **Large Files**: Very large log files may take time to process
- **Memory Usage**: Close other applications to free memory
- **Disk Space**: Ensure adequate free disk space

#### UI Responsiveness
- **Background Processing**: Allow time for initial log analysis
- **Filter Data**: Use search to limit displayed results
- **Close Tabs**: Close unused log file tabs to improve performance

---

## Analysis Issues

### Missing Policy Information

#### Policy Not Visible
- **Sync Timing**: Policy may have executed outside visible time range
- **Filter Settings**: Check if filters are hiding the policy
- **Multiple Files**: Policy may be in a different log file or time period

#### Incomplete Data
- **Log Rotation**: Policy information may span multiple log files
- **Timing Issues**: Load all related log files for complete picture
- **External Dependencies**: Some policies reference external components

### Error Interpretation

#### Common Error Patterns
- **Network Issues**: Timeout errors, connection failures
- **Permission Problems**: Access denied, privilege errors
- **Resource Constraints**: Disk space, memory limitations
- **Dependency Failures**: Missing prerequisites, installation order issues

#### Error Analysis Steps
1. **Read Full Context**
   - View complete log entry in detail modal
   - Check preceding and following log entries
   - Look for related error patterns

2. **Cross-Reference Time**
   - Compare timing with other policies
   - Check for system events at same time
   - Look for resource constraint messages

3. **Policy Dependencies**
   - Identify if policy requires other policies first
   - Check installation order and prerequisites
   - Verify user context and permissions

---

## Common Scenarios

### Repeated Policy Failures

#### Investigation Process
1. **Pattern Recognition**
   - Note exact times of failures
   - Check if failures occur consistently
   - Look for environmental patterns (network, power, etc.)

2. **Policy Analysis**
   - Review policy configuration in Intune portal
   - Check target device requirements
   - Verify policy compatibility with macOS version

3. **Resource Monitoring**
   - Check disk space during policy execution
   - Monitor network connectivity
   - Verify system resources aren't constrained

### Sync Performance Issues

#### Diagnosis Steps
1. **Duration Comparison**
   - Use multi-tab feature to compare sync times over different periods
   - Identify which policies take longest to complete
   - Look for increasing duration trends

2. **Network Analysis**
   - Check for timeout messages in logs
   - Verify network connectivity during sync times
   - Look for DNS resolution issues

3. **System Resources**
   - Monitor CPU and memory usage during syncs
   - Check for competing processes
   - Verify adequate disk space for downloads

### Policy Dependencies Not Met

#### Resolution Approach
1. **Dependency Mapping**
   - Identify required components for each policy
   - Check installation order requirements
   - Map policy relationships

2. **Prerequisites Verification**
   - Ensure required software is installed
   - Check system configuration requirements
   - Verify user permissions and context

3. **Execution Order**
   - Review policy deployment sequence
   - Adjust policy dependencies in Intune portal
   - Test deployment order with pilot devices

---

## Getting Help

### Log Collection for Support

When reporting issues, include:

#### System Information
- macOS version and build number
- Intune enrollment status and details
- Device model and specifications
- Company Portal version

#### Log Information
- Screenshots of error messages
- Relevant log entries (sanitized of sensitive data)
- Timeline of when issues occur
- Steps to reproduce the problem

#### Sanitization Guidelines
- Remove sensitive URLs, usernames, or internal server names
- Replace actual Policy IDs with placeholder GUIDs
- Remove domain-specific information
- Use IntuneLogWatch's copy functions to extract specific entries only

### Support Channels

#### GitHub Issues
- **Bug Reports**: Report application bugs and crashes
- **Feature Requests**: Suggest new features or improvements
- **Questions**: Ask for help with specific analysis scenarios

#### Documentation
- **Wiki Pages**: Browse this wiki for detailed guidance
- **CLI Guide**: See [CLI Tool Guide](IntuneLogWatch-CLI-Guide) for command-line usage
- **Best Practices**: Review [Features & Analysis](Features-and-Analysis) for tips

---

## Tips for IT Administrators

### Best Practices

#### Regular Monitoring
- **Weekly Reviews**: Check sync events weekly for failed policies
- **Trend Analysis**: Monitor policy success rates over time using comparison features
- **Documentation**: Keep notes on recurring issues and their solutions

#### Policy Management
- **GUID Tracking**: Use Policy IDs to correlate issues with Intune admin portal
- **Change Documentation**: Document policy changes and monitor their impact
- **Rollback Planning**: Keep historical logs for rollback reference

#### Support Optimization
- **Standard Procedures**: Develop standard log analysis procedures for support staff
- **Training Materials**: Create internal documentation using IntuneLogWatch screenshots
- **Escalation Criteria**: Define when to escalate issues based on log analysis

---

## Navigation

- **← Back to [Features & Analysis](Features-and-Analysis)**
- **Return to [Home](Home)**

---

*Still need help? Report issues on [GitHub](../issues) or contact your IT administrator.*
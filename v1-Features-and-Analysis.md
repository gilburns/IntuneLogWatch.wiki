# Features and Analysis (version 1.x)

**Advanced features, comparison tools, and export capabilities**

---

## Side-by-Side Comparison

### Multi-Tab Support
IntuneLogWatch supports opening multiple log files simultaneously for comprehensive analysis.

![Multi Tab Comparison](images/multi-tab.png)

#### Tab Features
- **Multiple Windows**: Open different log files in separate tabs
- **Source Labels**: Each tab shows the log source (filename or "Local Intune Logs")
- **Independent Analysis**: Each tab maintains its own sync event and policy view
- **Easy Switching**: Click tabs or use ⌘1, ⌘2, etc. keyboard shortcuts

### Use Cases for Comparison

#### Before/After Analysis
- **Policy Changes**: Compare logs before and after policy modifications
- **Update Impact**: Analyze how system updates affect policy deployment
- **Configuration Changes**: Track behavior differences after Intune configuration updates

#### Cross-Device Analysis
- **Device Differences**: Understand why policies behave differently on various devices
- **Hardware Variations**: Compare policy deployment across different Mac models
- **User Context**: Analyze differences between user-specific and device-wide policies

#### Time-Based Analysis
- **Historical Trends**: Track how sync patterns change over time
- **Performance Monitoring**: Compare sync duration and success rates across periods
- **Issue Tracking**: Monitor recurring problems over multiple sync cycles

---

## Copy and Export Features

### Policy ID Management

IntuneLogWatch provides multiple ways to copy and use Policy IDs for administrative tasks.

![Copy Policy ID](v1-copy-policy-id.png)

#### Copy Options
- **Standard Click**: Copy Policy ID (GUID) to clipboard
- **Option+Click**: Copy Graph Explorer URL for API access and scripting
- **Control+Click**: Copy Intune Portal URL for direct policy editing

#### Administrative Uses
- **Support Tickets**: Include Policy IDs in support requests for faster resolution
- **Portal Correlation**: Use copied GUIDs to find policies in Intune admin portal
- **API Access**: Use Graph Explorer URLs for automated policy management
- **Documentation**: Include Policy IDs in deployment documentation

### Log Entry Export

#### Individual Entry Details
Double-click any log entry for complete information:

![Log Entry Details Modal](images/log-details-modal.png)

- **Full Message**: View complete multi-line log messages
- **Copy Function**: Select and copy specific log entries
- **Context Information**: See timestamp, log level, and related entries
- **Support Documentation**: Extract relevant details for troubleshooting

#### Bulk Export Options
- **Select Multiple**: Use Shift+Click to select multiple log entries
- **Copy All**: Copy entire sync event logs for comprehensive analysis
- **Filter and Export**: Use search to find specific entries, then copy results

---

## Analysis Best Practices

### For IT Administrators

#### Regular Monitoring
- **Weekly Reviews**: Check sync events weekly for failed policies
- **Trend Analysis**: Monitor policy success rates over time
- **Performance Tracking**: Watch sync duration trends to identify issues

#### Policy Correlation
- **GUID Mapping**: Use Policy IDs to correlate issues with Intune admin portal
- **Error Patterns**: Track which policies consistently fail together
- **Dependency Analysis**: Identify policy dependencies and installation order issues

#### Historical Analysis
- **Log Archives**: Keep log files for trend analysis and historical reference
- **Comparison Studies**: Use multi-tab feature to compare current vs. historical performance
- **Change Impact**: Document policy changes and their impact on sync behavior

### Common Analysis Patterns

#### Failed Installation Analysis
1. **Identify Pattern**: Look for consistently failing policies
2. **Check Dependencies**: Verify if failed policies have prerequisites
3. **Review Timing**: Check if failures occur at specific times or conditions
4. **Resource Issues**: Look for disk space, network, or permission problems

#### Sync Performance Issues
1. **Duration Trends**: Monitor if sync times are increasing
2. **Policy Count**: Check if performance correlates with policy count
3. **Resource Usage**: Look for memory or CPU-related messages
4. **Network Issues**: Identify connectivity problems during syncs

#### Policy Dependencies
1. **Installation Order**: Track the sequence of policy execution
2. **Failure Cascades**: Identify when one failure causes others
3. **Prerequisite Checking**: Verify required components are installed first
4. **User Context**: Ensure user-specific policies run in correct context

---

## Advanced Features

### Smart Log Correlation
- **Policy Grouping**: Automatically groups related log entries by Policy ID
- **Timeline Correlation**: Shows relationships between events in time
- **Error Cascading**: Identifies when one error causes subsequent failures
- **Success Patterns**: Highlights successful deployment sequences for replication

### Real-Time Monitoring
- **Live Updates**: Monitor sync events as they happen (when analyzing local logs)
- **Progress Tracking**: See in-progress policies with real-time status updates
- **Immediate Alerts**: Visual indicators for new errors or warnings
- **Auto-Refresh**: Automatically reload local logs when new entries are detected

### Search and Filter
- **Global Search**: Find specific text across all log entries
- **Event Filtering**: Filter events by type.
- **Policy Filtering**: Filter by policy type, status, or name
- **Date Range**: Limit analysis to specific time periods
- **Error Focus**: Show only failed or warning policies

---

## FAQs

### Line of Business Applications
**Q: Why can't I see Line of Business app deployments in these logs?**

**A:** Line of Business (LOB) applications are delivered via MDM commands, not through the Intune Daemon. To find information about LOB deployments:
- Review system logs using Console.app
- Check installer logs in `/var/log/` for specific applications
- Look for MDM-related entries in system logs
- Use `log show` command with MDM predicates

### Policy Dependencies
**Q: How can I identify policy dependencies?**

**A:** Use the timeline view to:
- Look for policies that consistently install in the same order
- Check for policies that fail when others aren't present
- Review error messages mentioning missing components
- Compare successful vs. failed sync patterns

### Performance Optimization
**Q: My syncs are taking too long. How can I identify the cause?**

**A:** Analyze sync performance by:
- Comparing sync durations over time using multi-tab view
- Identifying which policies take the longest to complete
- Looking for network timeout messages in detailed logs
- Checking for resource constraint messages

---

## Navigation

- **← Back to [Interface Guide](v1-Interface-Guide)**
- **Next: [Troubleshooting](Troubleshooting) →**

---

*For more advanced analysis techniques, check our [troubleshooting guide](Troubleshooting) or ask questions on [GitHub Issues](../issues).*
# All Log Entries View

The All Log Entries View provides a comprehensive, unified view of every log entry from your Intune log file. Unlike the main interface which organizes logs by sync events and policies, this view presents all entries in a single, searchable list—perfect for deep analysis, troubleshooting, and discovering patterns across your entire log file.

![All Log Entries Overview](images/all-log-entries-overview.png)

---

## Table of Contents

- [What is the All Log Entries View?](#what-is-the-all-log-entries-view)
- [Why Use This View?](#why-use-this-view)
- [Accessing All Log Entries](#accessing-all-log-entries)
- [Understanding the Interface](#understanding-the-interface)
  - [Header Information](#header-information)
  - [Log Entry List](#log-entry-list)
  - [Entry Details](#entry-details)
- [Searching and Filtering](#searching-and-filtering)
- [Navigating Entries](#navigating-entries)
- [Use Cases](#use-cases)
- [Tips and Best Practices](#tips-and-best-practices)

---

## What is the All Log Entries View?

The All Log Entries View is a dedicated window that displays **every single log entry** from your currently loaded Intune log file in chronological order. This provides:

- A **complete, unfiltered view** of all log activity
- **Full-text search** across all entries
- **Chronological browsing** of events
- **Detailed inspection** of individual log lines
- **Context-free analysis** independent of policy or sync event groupings

Think of it as a "raw log viewer" but with powerful search and navigation capabilities that make it practical for real-world troubleshooting.

---

## Why Use This View?

The All Log Entries View is valuable when you need to:

### Cross-Policy Analysis
- Find patterns that span multiple policies
- Identify system-wide issues
- Track agent behavior across different operations

### Timeline Investigation
- See exactly what happened in chronological order
- Understand the sequence of events during a specific time period
- Correlate events across different components

### Exhaustive Search
- Search for specific error codes anywhere in the logs
- Find all occurrences of a particular string or identifier
- Discover log entries that might not be associated with a policy

### Root Cause Analysis
- Examine log entries before and after a specific event
- Look for initialization errors or startup issues
- Investigate background processes not tied to policy execution

### Data Export and Sharing
- Copy specific log entries for documentation
- Share raw log data with Microsoft support
- Extract information for tickets or reports

---

## Accessing All Log Entries

There are multiple ways to open the All Log Entries View:

### Method 1: Toolbar Button
Click the **"View All Log Entries"** button in the main toolbar (document with magnifying glass icon)

![Toolbar Button](images/all-entries-toolbar-button.png)

### Method 2: Menu Bar
Select **Window → View All Log Entries** from the menu bar

### Method 3: Keyboard Shortcut
Press **⌘⇧E** (Command + Shift + E)

**Note:** This view is only available when a log file is loaded. The button/menu item will be disabled if no log file is currently open.

---

## Understanding the Interface

The All Log Entries window is organized into three main sections:

![Interface Layout](images/all-entries-interface.png)

### Header Information

The top section displays key information about the loaded log file:

- **Source Title**: The name or identifier of the log file
- **Total Entry Count**: The exact number of log entries in the file
- **Date Range**: The time span covered by the log file (from earliest to latest entry)

![Header Section](images/all-entries-header.png)

This information helps you understand the scope and coverage of the data you're viewing.

### Log Entry List

The central section is a scrollable list showing all log entries:

![Entry List](images/all-entries-list.png)

Each entry in the list displays:

#### Timestamp
- **Full date and time** of the log entry
- **Format**: `MMM dd, yyyy HH:mm:ss` (e.g., "Dec 15, 2024 14:23:45")
- **Timezone**: Local device time

#### Log Level Indicator
Color-coded visual indicator showing the severity:
- 🔵 **Blue**: Info/Debug messages
- 🟡 **Yellow/Orange**: Warning messages
- 🔴 **Red**: Error messages
- ⚫ **Gray**: Verbose/Trace messages

#### Message Preview
- **First line** of the log message
- **Truncated** with "..." if the message is long
- **Searchable**: Matches highlight in search results

#### Category/Component
- Shows which part of the Intune agent generated this entry
- Examples: "PolicyManager", "AppInstaller", "NetworkManager"

### Entry Details

When you double click an entry from the list, the **details panel** shows:

![Entry Details](images/all-entries-detail.png)

- **Complete message text** (no truncation)
- **Full metadata**: Thread ID, process ID, component details
- **Stack traces** (if present in the log entry)
- **Formatted output** for readability

The detail view makes long or multi-line log entries easier to read and analyze.

---

## Searching and Filtering

The search functionality is one of the most powerful features of the All Log Entries View.

### Search Bar

Located at the top of the window, the search bar allows you to filter the entry list:

![Search Bar](images/all-entries-search.png)

**Search features:**
- **Real-time filtering**: Results update as you type
- **Case-insensitive**: Searches ignore uppercase/lowercase differences
- **Full-text search**: Searches through complete message content, not just previews
- **Metadata search**: Also searches component names and categories
- **Clear button**: × icon appears when search is active

### Search Examples

**Find specific error codes:**
```
0x87D13B95
```

**Locate policy-related entries:**
```
policyId
```

**Search for network issues:**
```
connection failed
```

**Find specific app installations:**
```
Microsoft Edge
```

**Search for timeouts:**
```
timeout
```

### Search Tips

**Use partial matches:**
- Search "install" to find "installation", "installing", "uninstall"
- Search "error" to catch all error-related entries

**Try different keywords:**
- If "fail" doesn't work, try "failure" or "failed"
- Search component names like "AppManager" or "PolicyEngine"

**Combine with manual filtering:**
- Search for a broad term
- Scroll through results to find specific patterns
- Select entries to view full details

---

## Navigating Entries

### List Navigation

**Scrolling:**
- Use **mouse wheel** or **trackpad** to scroll through entries
- **Scroll bar** on the right for quick jumps
- **Click and drag** the scroll handle for precise control

**Keyboard Navigation:**
- **↑/↓ Arrow keys**: Move between entries
- **Page Up/Down**: Jump by page
- **Home/End**: Go to first/last entry
- **Space**: Page down through entries

**Selection:**
- **Click** any entry to select and view details
- **Click and hold** to scroll while viewing detail
- Selected entry is **highlighted** in the list

### Timeline Navigation

Since entries are chronological, you can use the timestamps to navigate:

1. **Note the time range** in the header
2. **Estimate position** based on the date/time you're looking for
3. **Scroll to approximate location**
4. **Refine** by checking timestamps as you scroll

### Jumping to Context

If you find an interesting entry and want to see it in the context of a policy execution:

1. **Note the timestamp** of the entry
2. **Note the component** or policy-related information
3. **Close the All Log Entries view**
4. **Navigate to the sync event** from that time period in the main view
5. **Find the related policy** to see the full context

---

## Use Cases

### Troubleshooting Installation Failures

**Scenario**: An app installation failed, but you're not sure why.

**Steps:**
1. Open All Log Entries View
2. Search for the app name (e.g., "Microsoft Teams")
3. Scroll through the results chronologically
4. Look for error messages or warnings before the failure
5. Check for dependency issues, network problems, or permission errors

![Troubleshooting Example](images/all-entries-troubleshooting.png)

### Investigating Network Issues

**Scenario**: Policies are failing intermittently, possibly due to network problems.

**Steps:**
1. Search for "network", "connection", or "timeout"
2. Note the timestamps of network-related errors
3. Look for patterns (same time of day, specific networks)
4. Check for "No Connection" or interface change messages

### Analyzing Agent Behavior

**Scenario**: You want to understand what the Intune agent does during startup.

**Steps:**
1. Find the earliest timestamp in your log file
2. Scroll to the beginning of the list
3. Read through the initialization sequence
4. Identify which components start first and in what order

### Finding Undocumented Errors

**Scenario**: You're seeing an issue that doesn't appear in any policy execution.

**Steps:**
1. Search for key symptoms or error codes
2. Look for entries that aren't part of policy executions
3. Examine background processes and health checks
4. Note the component generating the messages

### Correlating Multiple Events

**Scenario**: You need to understand how multiple policies interact.

**Steps:**
1. Note the time window of interest
2. Scroll to entries from that timeframe
3. Read chronologically to see the interleaving of different operations
4. Identify dependencies or conflicts

### Extracting Data for Support

**Scenario**: Microsoft support needs specific log entries.

**Steps:**
1. Search for the relevant information
2. Select the entries of interest
3. Copy the full text from the detail panel
4. Paste into your support ticket or email

---

## Tips and Best Practices

### Effective Searching

**Start broad, then narrow:**
```
1. Search "error" → too many results
2. Refine to "error 0x87D" → better
3. Add more context: "error 0x87D13B95" → specific
```

**Use unique identifiers:**
- Policy IDs (GUIDs)
- Error codes (hex values)
- Bundle identifiers (com.company.app)
- Specific file paths

**Search for sequences:**
- If you find one relevant entry, note nearby timestamps
- Clear the search to see surrounding context
- Look at entries immediately before and after

### Reading Log Entries

**Pay attention to:**
- **Timestamp gaps**: Long pauses might indicate waiting or delays
- **Component changes**: Different components taking over a task
- **Log level progression**: Info → Warning → Error sequences
- **Repeated messages**: May indicate retry loops or ongoing issues

**Look for patterns:**
- Same error repeating at regular intervals
- Specific sequence that always leads to failure
- Messages that appear together consistently

### Performance Considerations

**Large log files:**
- Files with 50,000+ entries may take a moment to load
- Searching is still fast due to optimized indexing
- Scrolling large lists is smooth but may lag on older Macs

**Memory usage:**
- All Log Entries View loads the complete log into memory
- Very large files (100MB+) may impact performance
- Consider filtering at the OS level if files are extremely large

### Combining with Main View

The All Log Entries View complements the main interface:

**Use All Log Entries when:**
- You need to search across everything
- Timeline sequence is critical
- You're looking for non-policy events
- You want a complete, unfiltered view

**Use Main View when:**
- You're focused on specific policies
- You want to see policy-level summaries
- You need policy metadata and statistics
- You want to export or save specific policy executions

### Workflow Integration

**Discovery workflow:**
```
1. Start in Main View → Get overview
2. Notice an issue → Switch to All Log Entries
3. Search for details → Find root cause
4. Return to Main View → See policy context
5. Save to Clip Library → Preserve for reference
```

**Documentation workflow:**
```
1. Open All Log Entries View
2. Search for the scenario
3. Select relevant entries
4. Copy full text from detail panel
5. Paste into documentation
6. Include timestamps for reference
```

---

## Frequently Asked Questions

**Q: Does this view show entries from all loaded log files?**
A: No, it shows entries from the currently active log file only. If you load a different file, the view updates.

**Q: Can I export the entries to a file?**
A: Not directly from this view. Use the individual policy export features in the main view, or copy entries from the detail panel.

**Q: Are entries sorted newest-first or oldest-first?**
A: Entries are displayed in chronological order (oldest first), matching the order they appear in the source log file.

**Q: Can I filter by log level (errors only, etc.)?**
A: Currently, filtering is text-based only. To see only errors, search for "error" or look for red-colored entries.

**Q: Does searching affect performance?**
A: No, searching is very fast even on large log files with 50,000+ entries.

**Q: Can I have multiple All Log Entries windows open?**
A: No, only one window is shown at a time. Opening it again brings the existing window to the front.

**Q: What happens if I reload logs while this view is open?**
A: The view automatically updates with the new log file's entries.

**Q: Can I see which policy an entry belongs to?**
A: The entry metadata may include policy context, but for full policy details, you'll need to return to the main view.

---

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Open All Log Entries View | ⌘⇧E |
| Search entries | ⌘F |
| Clear search | Esc |
| Navigate entries | ↑/↓ |
| Page through entries | Page Up/Down |
| Jump to start | Home |
| Jump to end | End |
| Close window | ⌘W |

---

## Related Features

- **Policy Detail View**: See logs organized by policy execution
- **Sync Event View**: Browse logs grouped by sync events
- **Log Export**: Export policy logs to files
- **Clip Library**: Save important policy executions for later

---

## Limitations

**Current limitations:**
- No export-to-file functionality (copy/paste only)
- No sorting options (always chronological)
- Single window instance only

**Workarounds:**
- For exports: Copy entries from detail panel or use policy-level export
- For filtering: Use search to narrow results
- For sorting: Use the chronological nature to your advantage

---

## Advanced Techniques

### Finding Silent Failures

Some operations fail without triggering policy-level errors. To find them:

1. Search for "fail" or "error" in All Log Entries
2. Look for entries that don't appear in any policy execution
3. Check background processes and health check components
4. Note the component and search for more from that component

### Mapping Component Interactions

To understand how different agent components work together:

1. Pick a specific time window
2. Read entries chronologically
3. Note when components pass work to each other
4. Document the interaction sequence
5. Use this to understand normal vs. abnormal behavior

### Identifying Performance Issues

To find performance bottlenecks:

1. Look for large timestamp gaps
2. Search for "slow", "timeout", or "waiting"
3. Note which operations take unusually long
4. Compare similar operations to find outliers

---

**Need Help?**
If you encounter issues with the All Log Entries View, please [open an issue](https://github.com/gilburns/IntuneLogWatch/issues) on GitHub.

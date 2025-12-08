# Clip Library

The Clip Library is a powerful feature in IntuneLogWatch that allows you to save, organize, and manage important policy execution events for future reference. Think of it as a personal archive of significant Intune policy events that you want to preserve and revisit.

![Clip Library Overview](images/clip-library-overview.png)

---

## Table of Contents

- [What is the Clip Library?](#what-is-the-clip-library)
- [Why Use the Clip Library?](#why-use-the-clip-library)
- [Saving Clips](#saving-clips)
- [Viewing Your Clips](#viewing-your-clips)
- [Managing Clips](#managing-clips)
  - [Searching Clips](#searching-clips)
  - [Sorting Clips](#sorting-clips)
  - [Editing Clip Information](#editing-clip-information)
  - [Deleting Clips](#deleting-clips)
- [Clip Storage Location](#clip-storage-location)
- [Tips and Best Practices](#tips-and-best-practices)

---

## What is the Clip Library?

The Clip Library is a dedicated workspace within IntuneLogWatch where you can save snapshots of policy execution events. Each saved "clip" preserves:

- The complete policy execution details
- All associated log entries
- Policy metadata (type, status, timing, errors)
- Your custom notes and annotations
- The exact state of the policy at the time it was clipped

Clips are stored locally on your Mac and persist across app sessions, log reloads, and even system restarts.

---

## Why Use the Clip Library?

The Clip Library is useful for:

- **Troubleshooting**: Save problematic policy executions to compare with later runs
- **Documentation**: Build a library of examples for training or reference materials
- **Issue Tracking**: Preserve evidence of failures or errors for support tickets
- **Analysis**: Compare policy behavior across different time periods
- **Collaboration**: Share specific policy execution data with team members
- **Audit Trail**: Maintain a record of specific policy events for compliance or review

---

## Saving Clips

### From the Log Details View

1. **Navigate to a policy** in the main IntuneLogWatch interface by selecting a sync event and then a policy

2. **Click the "Save to Clip Library" button** (scissors icon) in the Policy Actions section

![Save to Clip Library Button](images/save-clip-button.png)

3. **The Clip Event Dialog opens**, allowing you to customize your clip:

![Clip Event Dialog](images/clip-event-dialog.png)

   - **Custom Name** (optional): Enter a descriptive name for this clip. If left empty, the policy's display name will be used
   - **Notes** (optional): Add context, observations, or any information you want to remember about this event

4. **Click "Save to Library"** to save the clip

The policy execution is now preserved in your Clip Library with all its log entries and metadata.

### Quick Access to Clip Library

Access the Clip Library from:
- **Menu Bar**: Window → Clip Library
- **Bottom Action Bar**: Click the "Clip Library" button
- **Keyboard Shortcut**: ⌘L

---

## Viewing Your Clips

The Clip Library window uses a split-view design:

![Clip Library Split View](images/clip-library-splitview.png)

### Left Sidebar: Clip List

The sidebar displays all your saved clips as a scrollable list. Each clip row shows:

- **App Icon**: Visual identifier for the policy type and application
- **Policy Name**: Either your custom name or the policy's display name
- **Status Indicator**: Color-coded dot (green=completed, red=failed, orange=warning, blue=running)
- **Event Date**: When the original policy execution occurred
- **Clipped Date**: When you saved this clip
- **Notes Preview**: First line of your notes (if any)
- **Error/Warning Indicators**: Icons showing if the policy had errors or warnings

![Clip List Row](images/clip-row-detail.png)

### Hover Actions

When you hover over a clip in the list, action buttons appear:

- **Reveal in Finder** (folder icon): Opens Finder and selects the clip's JSON file
- **Delete Clip** (trash icon): Removes the clip from your library

![Hover Actions](images/clip-hover-actions.png)

### Right Panel: Clip Detail View

When you select a clip, the detail view shows:

- **Your Notes Section**: Your custom title and notes
- **Complete Policy Information**: All the details from the original policy execution
- **Policy Metadata**: Type, status, timing, policy ID
- **Log Timeline**: All log entries in timeline or raw log view
- **Action Buttons**: Same actions available in the main policy detail view (Clipping button not available for a Clip)

![Clip Detail View](images/clip-detail-view.png)

---

## Managing Clips

### Searching Clips

The search bar at the top of the sidebar lets you quickly find clips:

![Search Bar](images/clip-search.png)

**Search looks through:**
- Policy/clip names (both custom and original)
- Notes content
- Policy IDs

**Search behavior:**
- Case-insensitive
- Real-time filtering as you type
- Automatically scrolls to show matching results
- Clear search with the × button

### Sorting Clips

Use the Sort By dropdown to organize your clips:

![Sort Options](images/clip-sort-options.png)

**Available sort options:**
- **Clipped Date (Newest First)** - Default, most recently saved clips first
- **Clipped Date (Oldest First)** - Shows your earliest clips first
- **Event Date (Newest First)** - Sort by when the policy actually executed (newest first)
- **Event Date (Oldest First)** - Sort by when the policy actually executed (oldest first)
- **Name (A-Z)** - Alphabetical by policy/clip name
- **Name (Z-A)** - Reverse alphabetical

### Editing Clip Information

You can update a clip's custom name and notes at any time:

1. **Select the clip** you want to edit
2. **Click the "Edit" button** in the top-right of the detail view
3. **Modify the information:**
   - Update the custom title
   - Add, edit, or remove notes
4. **Click "Save"** to apply changes or "Cancel" to discard

![Editing Clip](images/clip-edit-mode.png)

The changes are reflected immediately in both the list view and detail view.

### Deleting Clips

There are two ways to delete a clip:

**Method 1: Hover Action**
1. Hover over the clip in the sidebar
2. Click the trash icon that appears

**Method 2: Detail View**
1. Select the clip
2. Click the "Delete" button in the top-right

![Delete Confirmation](images/clip-delete-confirmation.png)
Both methods show a confirmation dialog before permanently removing the clip.

**⚠️ Warning:** Deletion is permanent and cannot be undone!

---

## Clip Storage Location

Clips are stored as JSON files on your Mac at:

```
~/Library/Application Support/IntuneLogWatch/ClippedEvents/
```

### Storage Information

The bottom of the sidebar shows:
- **Total clip count**
- **Total storage size** of all clips
- **Folder icon**: Click to reveal the ClippedEvents folder in Finder

![Storage Info](images/clip-storage-info.png)

### Backup and Sharing

Since clips are stored as individual JSON files, you can:
- **Back them up** by copying the ClippedEvents folder
- **Share clips** by sending the JSON files to colleagues
- **Archive old clips** by moving them to another location
- **Import clips** by copying JSON files into the ClippedEvents folder

---
## Quick Look Preview
Now includes a Quick Look Extension to preview content of .ilwclip files. These are the files you create when saving a log event to your Clip Library.
![Log Entry Details Modal](images/quick-look-preview.png)
This is an easy way to preview the content of the file before importing, or launching the IntuneLogWatch application.

---

## Tips and Best Practices

### Naming Conventions

Use descriptive custom names to make clips easier to find:
- ✅ "Company Portal - Installation Failure - Dec 2024"
- ✅ "MDM Profile - First Deployment Success"
- ❌ "test1" or "clip"

### Effective Note-Taking

Make your notes valuable for future reference:
- **What happened**: Brief description of the event
- **Why it matters**: Why you saved this clip
- **Context**: User, device, or environmental factors
- **Resolution**: How the issue was resolved (if applicable)

**Example:**
```
Installation failed with error 0x87D13B95.
User: john.doe@company.com
Issue: Missing dependency (MS Edge) on fresh Mac
Resolution: Installed Edge manually, then policy succeeded
Reference: Ticket #12345
```

### Organization Strategies

**By Issue Type:**
- Save failed installations separately from successful ones
- Group by error code or failure reason

**By Time Period:**
- Use Event Date sorting to track changes over time
- Compare "before and after" for troubleshooting

**For Documentation:**
- Save examples of each policy type
- Preserve both success and failure cases
- Include notes about configuration details

### Regular Maintenance

- **Review periodically**: Delete outdated clips that are no longer relevant
- **Monitor storage**: Large clip libraries can take up disk space
- **Export important clips**: Back up critical examples outside the app

### Performance Considerations

- The Clip Library can handle hundreds of clips efficiently
- Very large clip libraries (1000+ clips) may take longer to search
- Each clip preserves all log entries, so file sizes can vary significantly

---

## Frequently Asked Questions

**Q: Do clips survive log file reloads?**
A: Yes! Clips are independent of the source log files and persist permanently.

**Q: Can I edit the actual policy data in a clip?**
A: No. You can only edit the custom name and notes. The policy execution data is read-only.

**Q: What happens to clips if I uninstall IntuneLogWatch?**
A: Clips remain in `~/Library/Application Support/IntuneLogWatch/` unless you manually delete them.

**Q: Can I export clips to share with others?**
A: Yes! Each clip is a standalone JSON file that can be copied and shared. Recipients can place them in their ClippedEvents folder.

**Q: Is there a limit to how many clips I can save?**
A: No enforced limit, but very large libraries (1000+) may impact search performance.

**Q: Can I save the same policy multiple times?**
A: Yes! You might want to clip the same policy at different times to compare behavior.

---

## Related Features

- **Policy Detail View**: Where you can save clips from
- **Log Export**: Export policy logs to files (different from clips)
- **PDF Export**: Generate PDF reports of policy executions

---

**Need Help?**
If you encounter issues with the Clip Library, please [open an issue](https://github.com/gilburns/IntuneLogWatch/issues) on GitHub.

# New feature — fictional decisions and draft

| Question | Confirmed in example |
|---|---|
| Default? | Comfortable |
| Where? | Profile preference |
| Persistence? | On the same device across sessions |
| Scope? | Item list and item detail views |
| Overflow? | Text wraps within its container; no horizontal overflow caused by the preference |

These are synthetic decisions, not real PO approvals.

**User Story:** As a user, I want to choose a display density so that I can view work items comfortably.

**AC#1: Display and save the density preference**

**Given**
- The user is viewing profile preferences.

**Then**
- Display Compact and Comfortable options.
- Select Comfortable by default when no preference has been saved.

**When**
- The user changes the density preference.

**Then**
- Save the selected preference on the device and restore it in subsequent sessions on that device.

**AC#2: Apply the selected density**

**Given**
- The user is viewing an item list or item detail view.

**Then**
- Apply the saved density preference.
- Wrap text within its container without introducing horizontal overflow due to the preference.

Review checkpoint: confirm implementation-independent definitions of Compact and Comfortable if QA needs measurable layout values. Draft remains Markdown pending review; no HTML has been requested.

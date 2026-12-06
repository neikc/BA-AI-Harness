# Approved draft (synthetic)

**User Story:** As a user preparing work items, I want to undo an accidental selection before the item is claimed so that the item becomes available again.

**AC#1: Display the Undo selection action**

**Given**
- The user is viewing a work item.

**Then**
- Display "Undo selection" when the item is Selected and has not been claimed by another user.

**AC#2: Undo selection**

**Given**
- The work item is eligible for Undo selection.

**When**
- The user selects "Undo selection".

**Then**
- Return the item to Available.
- Display the updated status using the existing status display behavior.
- If the item is no longer eligible at submission, reject the action and display an error.

Illustrative checkpoint: content approved; explicit render request received. See `rendered.html` for the same AC content, without the User Story wrapper.

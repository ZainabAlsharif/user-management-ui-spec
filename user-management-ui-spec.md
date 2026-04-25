# User Management Screen — UI Specification

**Version:** 1.0  
**Date:** 2026-04-25  
**Audience:** Software Developers  

---

## 1. Overview

The User Management screen allows administrators to view, create, edit, and manage user accounts within the system. It is a split-panel layout: the left panel displays a sortable, filterable user list table, and the right panel displays a form for creating or editing a user.

---

## 2. Layout

```
+---------------------------------------------------------------+
|  [+ New User]  [✓ Hide Disabled User]         [Save User]    |
+-----------------------------+---------------------------------+
|                             |                                 |
|   User List Table           |   User Detail / New User Form  |
|   (left panel)              |   (right panel)                 |
|                             |                                 |
+-----------------------------+---------------------------------+
```

- The screen is divided into **two horizontal panels** separated by a vertical divider.
- The **toolbar** spans the full width at the top.
- Both panels are visible simultaneously (no tabs or toggles between them).

---

## 3. Initial State (Page Load)

- The **user list table** is populated with all **enabled** users by default (because "Hide Disabled User" is checked by default).
- The table is **sorted by ID ascending** by default.
- The **right panel** shows the heading **"New User"** with all form fields empty and ready for input.
- The **Save User** button is visible but should be **disabled** (or styled as inactive) until required fields are filled.

---

## 4. Toolbar

Located at the very top of the screen, spanning full width.

### 4.1 `+ New User` Button (Left-aligned)

| Property | Value |
|---|---|
| Label | `+ New User` |
| Position | Top-left |
| Style | Outlined/secondary button |

**Behavior:**
- Clicking this button resets the right-panel form to its empty "New User" state.
- Any unsaved data in the form is discarded (optionally: show a confirmation dialog if the form is dirty).
- Deselects any currently selected row in the user list.

---

### 4.2 `Hide Disabled User` Checkbox (Left-aligned, beside New User button)

| Property | Value |
|---|---|
| Label | `Hide Disabled User` |
| Default State | **Checked** |
| Position | Top-left, to the right of the New User button |

**Behavior:**
- **Checked (default):** Only users where `Enabled = true` are shown in the table.
- **Unchecked:** All users (enabled and disabled) are shown in the table.
- Toggling this checkbox immediately re-filters the table without a page reload.

---

### 4.3 `Save User` Button (Right-aligned)

| Property | Value |
|---|---|
| Label | `Save User` |
| Position | Top-right |
| Style | Primary (filled/blue) button |

**Behavior:**
- Submits the form in the right panel.
- If the form is in **New User** mode: creates a new user record and adds a new row to the table.
- If the form is in **Edit User** mode: updates the existing user record and refreshes the corresponding row in the table.
- On success: show a success notification (e.g., toast/snackbar). The form may reset to "New User" state or remain on the saved user (TBD by product).
- On failure: show an inline error message or error notification.
- **Validation** must pass before submission (see Section 6.3).

---

## 5. Left Panel — User List Table

### 5.1 Columns

| Column | Data Type | Sortable | Filterable |
|---|---|---|---|
| ID | Integer | Yes | Yes |
| User Name | String | Yes | Yes |
| Email | String | Yes | Yes |
| Enabled | Boolean (`true` / `false`) | Yes | Yes |

### 5.2 Column Headers

Each column header includes:
- **Column label** (text)
- **Sort toggle icon** (▲▼): clicking cycles through Ascending → Descending → Default
- **Filter icon** (funnel/filter symbol): clicking opens a filter input or dropdown specific to that column

### 5.3 Sorting

- Default sort: **ID Ascending**.
- Clicking a sort icon toggles between ascending and descending for that column.
- Only one column can be the active sort column at a time.
- The active sort direction is visually indicated (e.g., highlighted arrow).

### 5.4 Filtering

- Each column supports independent filtering via the filter icon in its header.
- Text columns (User Name, Email): free-text substring filter input.
- Numeric column (ID): exact match or range filter input.
- Boolean column (Enabled): dropdown with options `All`, `true`, `false`.
- Filters are applied immediately (live filtering) or on pressing Enter/clicking Apply (TBD).
- Multiple column filters can be active simultaneously (AND logic).

### 5.5 Row Selection

- Clicking a row **selects** it (highlighted row, e.g., blue/dark background).
- Selecting a row **populates the right panel form** with that user's data and switches the form to **Edit User** mode.
- Only one row can be selected at a time.
- The selected row stays highlighted while the user edits in the right panel.

### 5.6 Empty State

- If no users match the current filter, display a message such as: *"No users found."* centered in the table body.

---

## 6. Right Panel — User Form

The right panel shows a form used for both **creating** a new user and **editing** an existing user.

### 6.1 Panel Header

| State | Heading Text |
|---|---|
| No row selected / New User mode | `New User` |
| Row selected / Edit mode | `Edit User` (or the selected user's display name) |

---

### 6.2 Form Fields

| Field | Type | Required | Placeholder / Default | Notes |
|---|---|---|---|---|
| Username | Text input | Yes | *(empty)* | Unique identifier; no spaces recommended |
| Display Name | Text input | No | *(empty)* | Human-readable full name |
| Phone | Text input | No | *(empty)* | Phone number; consider format hint |
| Email | Text input | Yes | *(empty)* | Must be valid email format |
| User Roles | Multi-select dropdown | Yes | `Select user roles...` | Options: `Guest`, `Admin`, `SuperAdmin` |
| Enabled | Checkbox | No | Unchecked | When checked, user is active/enabled |

---

### 6.3 Validation Rules

| Field | Rule |
|---|---|
| Username | Required; must be non-empty; must be unique (validated server-side) |
| Email | Required; must match standard email format (e.g., `user@domain.com`) |
| User Roles | At least one role must be selected |
| Phone | Optional; if provided, should match a valid phone number pattern |

- Validation is triggered on **form submission** (Save User click).
- Optionally, field-level validation can be triggered on **blur** (when the user leaves a field).
- Invalid fields are highlighted (e.g., red border) with an inline error message below the field.

---

### 6.4 User Roles Dropdown (Multi-select)

| Property | Value |
|---|---|
| Type | Multi-select dropdown |
| Placeholder | `Select user roles...` |
| Available Options | `Guest`, `Admin`, `SuperAdmin` |
| Default selection | None (for new user) |
| Selection highlight | Selected option shown in blue/primary color |

**Behavior:**
- Clicking the field opens a dropdown list.
- Multiple options can be selected simultaneously.
- Selected roles appear as tags/chips inside the field or are highlighted in the dropdown list.
- Clicking an already-selected role deselects it.
- The dropdown closes when clicking outside of it.

---

### 6.5 Enabled Checkbox

| Property | Value |
|---|---|
| Type | Checkbox |
| Label | `Enabled` |
| Default | Unchecked (new user is disabled by default) |

**Behavior:**
- When checked: the user account will be active (`Enabled = true`).
- When unchecked: the user account will be inactive/disabled (`Enabled = false`).
- In **Edit** mode: reflects the current enabled status of the selected user.

---

### 6.6 Edit Mode (Row Selected)

When a user row is selected from the left-panel table:
1. The right panel heading updates to `Edit User` (or the user's name).
2. All form fields are pre-populated with the selected user's data.
3. The `Save User` button updates the existing user instead of creating a new one.
4. Clicking `+ New User` clears the form and returns to New User mode.

---

## 7. Behavior Summary Table

| Action | Result |
|---|---|
| Page loads | Table shows enabled users; right panel shows empty New User form |
| Click `+ New User` | Form clears; right panel shows New User heading; table row deselected |
| Uncheck `Hide Disabled User` | Table re-filters to show all users (enabled + disabled) |
| Click table column sort icon | Table rows re-sorted by selected column |
| Click table column filter icon | Filter input appears for that column |
| Click a table row | Row highlights; form populates with user data (Edit mode) |
| Fill form + Click `Save User` (New) | Validates form; creates user; adds row to table; shows success message |
| Fill form + Click `Save User` (Edit) | Validates form; updates user; refreshes table row; shows success message |
| Validation fails on Save | Highlights invalid fields; shows error messages; does not submit |

---

## 8. Non-Functional Requirements

- **Responsiveness:** The layout should adapt gracefully to smaller screen widths. On mobile, the two panels may stack vertically (table on top, form below).
- **Accessibility:** All form fields must have associated `<label>` elements. Buttons must be keyboard-focusable. Table must use proper `<thead>` / `<tbody>` semantics.
- **Performance:** Table filtering and sorting should be near-instant for up to 10,000 records (client-side); beyond that, server-side pagination/filtering should be considered.
- **Permissions:** This screen should only be accessible to users with `Admin` or `SuperAdmin` roles.

---

## 9. Error & Success States

| Scenario | UI Response |
|---|---|
| Save successful | Green toast/snackbar: *"User saved successfully."* |
| Save failed (server error) | Red toast/snackbar: *"Failed to save user. Please try again."* |
| Username already exists | Inline error under Username field: *"Username is already taken."* |
| Invalid email format | Inline error under Email field: *"Please enter a valid email address."* |
| No role selected | Inline error under User Roles field: *"Please select at least one role."* |
| Network error | Error banner or modal notifying the user to check connectivity |

---

## 10. Glossary

| Term | Definition |
|---|---|
| Enabled | A flag indicating whether the user account is active and can log in |
| User Roles | Permissions level assigned to a user: `Guest`, `Admin`, or `SuperAdmin` |
| New User Mode | Right panel state when no table row is selected; form is empty |
| Edit User Mode | Right panel state when a table row is selected; form is pre-populated |
| Hide Disabled User | A filter toggle that hides users with `Enabled = false` from the table |

# user-management-ui-spec
UI specification document for user management screen

## 1. Overview
This document describes the user interface requirements for the User Management Screen. It will guide developers in implementing the UI.

---

## 2. Initial State
- The page displays a list of users on the left side.
- The "New User" form is visible on the right side.
- By default, only enabled users are displayed.
- "Hide Disabled User" checkbox is checked.

---

## 3. UI Components

### 3.1 Buttons
- **+ New User**
  - Clears the form for new user creation.
- **Save User**
  - Saves the user data.
- **Hide Disabled User (Checkbox)**
  - Toggles visibility of disabled users.

---

### 3.2 User List Table
Columns:
- ID
- User Name
- Email
- Enabled (true/false)

Features:
- Sorting by columns
- Filtering option

---

### 3.3 User Form (Right Panel)

Fields:
- Username (Text Input)
- Display Name (Text Input)
- Phone (Text Input)
- Email (Text Input)
- User Roles (Dropdown)
  - Guest
  - Admin
  - SuperAdmin
- Enabled (Checkbox)

---

## 4. Behavior

### 4.1 Adding New User
- Click "+ New User"
- Form is cleared
- User enters data
- Click "Save User"
- New user appears in the list

---

### 4.2 Editing User
- Select user from table
- Form is filled automatically
- Edit fields
- Click "Save User"

---

### 4.3 Hide Disabled Users
- If checkbox is checked → disabled users hidden
- If unchecked → all users visible

---

### 4.4 Validation
- Username cannot be empty
- Email must be valid format
- At least one role must be selected

---

## 5. Notes
- The UI should be responsive
- Error messages should be user-friendly
- Data should be updated in real-time after saving

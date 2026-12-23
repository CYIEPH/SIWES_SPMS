# Use-Case Descriptions

## 1. Purpose

This document explains the main interactions between users and the Student Profile Management System (SPMS). The use-case diagram provides the overview; these descriptions add the expected behaviour.

## 2. Actors

| Actor | Description |
|---|---|
| Student | A registered student who can access and maintain their own profile. |
| Administrator | An authorized user who manages student records. |

The administrator is assumed to have a separate role and permissions from an ordinary student. A student must not gain administrator access simply by changing a URL or submitting a modified form.

## 3. Student use cases

### UC-S01 — Register account

- **Primary actor:** Student
- **Goal:** Create a student account.
- **Preconditions:** The registration page is available; the student does not already have an account using the same unique identifier.
- **Main flow:**
  1. Student opens the registration page.
  2. System displays the registration form.
  3. Student enters the required details and submits the form.
  4. System validates required fields and checks uniqueness of the account identifier.
  5. System securely stores the account information.
  6. System confirms successful registration and directs the student to log in.
- **Alternative / exception flows:**
  - If required information is missing or invalid, the system displays field-level feedback.
  - If the account identifier is already registered, the system asks the student to use the existing account or correct the identifier.
  - If saving fails, the system displays a safe error message and does not claim that registration succeeded.
- **Postcondition:** A student account exists, or no account is created.

### UC-S02 — Log in

- **Primary actor:** Student or Administrator
- **Goal:** Access the appropriate area of SPMS.
- **Preconditions:** The user has an account and the account is permitted to sign in.
- **Main flow:**
  1. User opens the login page.
  2. User enters the required credentials.
  3. System validates the submitted credentials.
  4. System creates an authenticated session.
  5. System directs the user to the dashboard appropriate to their role.
- **Alternative / exception flows:**
  - If credentials are incorrect, the system displays a generic authentication error.
  - If fields are missing, the system requests the missing information.
  - If the account is inactive or blocked, the system denies access and displays an appropriate message.
- **Postcondition:** A valid session exists, or the user remains unauthenticated.

### UC-S03 — View own profile

- **Primary actor:** Student
- **Goal:** View their own saved profile information.
- **Preconditions:** Student is authenticated.
- **Main flow:**
  1. Student opens the profile page.
  2. System retrieves the profile belonging to the authenticated student.
  3. System displays the available profile information.
- **Alternative / exception flows:**
  - If profile information is incomplete, the system indicates which information is missing.
  - If the profile cannot be retrieved, the system displays an error without exposing another student's information.
- **Postcondition:** The student's profile is displayed, or an error state is shown.

### UC-S04 — Update own profile

- **Primary actor:** Student
- **Goal:** Change permitted information in their own profile.
- **Preconditions:** Student is authenticated and has a profile.
- **Main flow:**
  1. Student opens the profile update page.
  2. System displays the current editable information.
  3. Student changes permitted fields and submits the form.
  4. System validates the submitted values.
  5. System saves the changes.
  6. System confirms the update and displays the updated profile.
- **Alternative / exception flows:**
  - Invalid values are rejected with useful feedback.
  - Fields not permitted for student editing remain unchanged.
  - If saving fails, the system reports the failure and preserves the previous saved values.
- **Postcondition:** Permitted profile fields are updated, or the previous record remains unchanged.

### UC-S05 — Log out

- **Primary actor:** Student or Administrator
- **Goal:** End the authenticated session.
- **Preconditions:** User is authenticated.
- **Main flow:**
  1. User selects Logout.
  2. System invalidates the active session.
  3. System redirects the user to a public page or login page.
- **Postcondition:** The previous authenticated session can no longer be used.

## 4. Administrator use cases

### UC-A01 — View all students

- **Primary actor:** Administrator
- **Goal:** View the student records managed by SPMS.
- **Preconditions:** Administrator is authenticated and authorized.
- **Main flow:**
  1. Administrator opens the student records page.
  2. System retrieves student records.
  3. System displays the records in a readable list or table.
- **Alternative / exception flows:** If no records exist, show an empty state. If retrieval fails, show an error state.
- **Postcondition:** The student list is displayed.

### UC-A02 — View student details

- **Primary actor:** Administrator
- **Goal:** Inspect one student's record.
- **Preconditions:** Administrator is authenticated; the selected student record exists.
- **Main flow:**
  1. Administrator selects a student from the list.
  2. System retrieves that student's record.
  3. System displays the details.
- **Alternative / exception flows:** If the record does not exist, display a not-found message.
- **Postcondition:** The selected student's details are displayed.

### UC-A03 — Add student record

- **Primary actor:** Administrator
- **Goal:** Add a student record.
- **Preconditions:** Administrator is authenticated and authorized.
- **Main flow:**
  1. Administrator opens the Add Student page.
  2. System displays the student form.
  3. Administrator enters the required details and submits.
  4. System validates the details and checks unique identifiers.
  5. System saves the student record.
  6. System confirms success and returns to the records list or detail page.
- **Alternative / exception flows:** Invalid or duplicate data is rejected; a database failure produces an error and no false success confirmation.
- **Postcondition:** A new student record exists, or no record is added.

### UC-A04 — Edit student record

- **Primary actor:** Administrator
- **Goal:** Correct or update an existing student record.
- **Preconditions:** Administrator is authenticated; the record exists.
- **Main flow:**
  1. Administrator selects a student record and chooses Edit.
  2. System displays the current values.
  3. Administrator changes permitted fields and submits.
  4. System validates and saves the changes.
  5. System confirms the update.
- **Alternative / exception flows:** Invalid values are rejected; if the record no longer exists, display a not-found message; if saving fails, retain the previous values.
- **Postcondition:** The selected record is updated, or remains unchanged.

### UC-A05 — Delete student record

- **Primary actor:** Administrator
- **Goal:** Remove a student record when authorized.
- **Preconditions:** Administrator is authenticated; the record exists; deletion is permitted by project policy.
- **Main flow:**
  1. Administrator selects Delete for a student record.
  2. System displays the identity of the selected record and asks for confirmation.
  3. Administrator confirms the action.
  4. System performs the deletion.
  5. System confirms completion and refreshes the records list.
- **Alternative / exception flows:**
  - If the administrator cancels, no deletion occurs.
  - If the record cannot be deleted, display a safe error.
- **Postcondition:** The record is deleted, or it remains unchanged.

## 5. Requirements to confirm

Before implementation, the project team should decide:

1. Which fields are mandatory during student registration?
2. Is the student identifier (for example, matriculation number) unique?
3. Can students edit all profile fields, or only selected fields?
4. Can administrators create login accounts, or only student records?
5. Does deletion mean permanent deletion, or should records be deactivated?
6. Is there a password reset process in the project scope?

Do not treat unanswered questions as implemented features.

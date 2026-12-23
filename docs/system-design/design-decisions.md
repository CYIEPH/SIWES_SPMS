# SPMS Design Decisions and Open Questions

## 1. Purpose

This document records the assumptions and design decisions that affect the system-design artefacts. It should be updated when the project team confirms or changes a requirement.

## 2. Initial decisions

| ID | Decision / assumption | Reason |
|---|---|---|
| DD-01 | SPMS has two roles: Student and Administrator. | These are the two primary user groups in the current project scope. |
| DD-02 | Student and administrator dashboards are separate. | Their tasks and permissions differ. |
| DD-03 | Students can view and update their own profiles. | This is a core student-facing function. |
| DD-04 | Administrators can manage student records. | This supports administrative record maintenance. |
| DD-05 | Login directs users to a role-appropriate dashboard. | Users should land in the correct area after authentication. |
| DD-06 | Deletion requires confirmation. | It reduces accidental record removal. |
| DD-07 | Wireframes use sample data only. | Real student personal information should not be exposed in design artefacts. |

## 3. Open questions

The following points need confirmation before implementation:

- What exact fields belong in a student profile?
- Which fields can a student edit?
- What identifier uniquely identifies a student?
- Does student self-registration create both a user account and a profile record?
- Can an administrator create an account, or only a student record?
- Should deletion be permanent or should the record be deactivated?
- Is profile-photo upload required?
- Is password reset included in the initial version?

## 4. Change log

| Date | Change | Updated by |
|---|---|---|
| 2026-12-23 | Initial proposed system-design package created. | Project team |

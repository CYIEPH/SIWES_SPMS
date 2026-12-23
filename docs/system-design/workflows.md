# SPMS Workflows

## 1. Purpose

A workflow describes the sequence of activities and decisions in a process. These diagrams show the proposed behaviour of the main SPMS operations.

## 2. Student registration

```mermaid
flowchart TD
    A([Start]) --> B[Open registration page]
    B --> C[Enter student details]
    C --> D[Submit registration form]
    D --> E{Input valid?}
    E -- No --> F[Show validation errors]
    F --> C
    E -- Yes --> G{Identifier already exists?}
    G -- Yes --> H[Show duplicate identifier message]
    H --> C
    G -- No --> I[Create student account]
    I --> J{Save successful?}
    J -- No --> K[Show safe error message]
    J -- Yes --> L[Show registration confirmation]
    L --> M[Go to login]
    K --> N([End])
    M --> N
```

## 3. Login

```mermaid
flowchart TD
    A([Start]) --> B[Open login page]
    B --> C[Enter credentials]
    C --> D[Submit credentials]
    D --> E{Credentials valid?}
    E -- No --> F[Show authentication error]
    F --> C
    E -- Yes --> G{Determine user role}
    G -- Student --> H[Open student dashboard]
    G -- Administrator --> I[Open admin dashboard]
    H --> J([End])
    I --> J
```

## 4. Student profile update

```mermaid
flowchart TD
    A([Start]) --> B[Student signs in]
    B --> C[Open own profile]
    C --> D[Choose Update Profile]
    D --> E[Display current editable details]
    E --> F[Edit permitted fields]
    F --> G[Submit changes]
    G --> H{Input valid?}
    H -- No --> I[Display validation feedback]
    I --> F
    H -- Yes --> J[Save profile changes]
    J --> K{Save successful?}
    K -- No --> L[Display error; keep previous saved data]
    K -- Yes --> M[Display update confirmation]
    L --> N([End])
    M --> O[Display updated profile]
    O --> N
```

## 5. Administrator manages a student record

```mermaid
flowchart TD
    A([Start]) --> B[Administrator signs in]
    B --> C[Open student records]
    C --> D[Select an operation]
    D --> E{Operation}
    E -- View --> F[Open student details]
    E -- Add --> G[Enter new student details]
    E -- Edit --> H[Edit existing student details]
    E -- Delete --> I[Request deletion confirmation]
    F --> J([Return to records list])
    G --> K[Validate and save new record]
    H --> L[Validate and save changes]
    I --> M{Administrator confirms?}
    M -- No --> J
    M -- Yes --> N[Delete selected record]
    K --> J
    L --> J
    N --> J
```

## 6. Logout

```mermaid
flowchart TD
    A([Start]) --> B[User selects Logout]
    B --> C[Invalidate authenticated session]
    C --> D[Redirect to public page or login]
    D --> E([End])
```

## 7. Workflow notes

- These are logical workflows, not screen designs.
- A failed validation should return the user to the relevant form with useful feedback.
- Role checks must be enforced on the server, not only by hiding navigation links.
- Destructive operations such as deletion should require confirmation.
- The system should not display a success message unless the operation actually succeeds.

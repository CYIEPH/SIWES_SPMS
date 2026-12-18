
# Day 3: Practical — Git Branching, Merging and Conflict Resolution

## 1. Practical Overview

In this exercise, you will create a local Git repository and practise working with multiple branches.

You will create a simple project, develop separate features on different branches, merge the branches and deliberately produce a merge conflict.

You will also create a `.gitignore` file and observe how Git handles ignored files.

This exercise is designed to help you understand how Git supports real software development.

## 2. Requirements

- Windows 10 or Windows 11.
- Git installed.
- Visual Studio Code.
- PowerShell or the VS Code integrated terminal.
- Basic understanding of Git commands from Day 2.

## 3. Important Preparation

Use a separate practice repository.

Do not perform this exercise inside:

`C:\xampp\htdocs\SIWES_SPMS`

We will create:

`C:\Git-Practice\Week1-Day3`

This keeps the training exercise separate from the actual Student Profile Management System.

## 4. Step 1 — Create the Practice Repository

Open PowerShell.

Run:

```powershell
mkdir C:\Git-Practice\Week1-Day3
```

Enter the directory:

```powershell
cd C:\Git-Practice\Week1-Day3
```

Initialize Git:

```bash
git init
```

Check the repository:

```bash
git status
```

## 5. Step 2 — Configure the Local Identity

Set a practice identity:

```bash
git config --local user.name "Practice Developer"
git config --local user.email "practice@example.com"
```

Verify:

```bash
git config --show-origin --get user.name
git config --show-origin --get user.email
```

These are example identities for this local exercise. They do not need to belong to a real GitHub account.

## 6. Step 3 — Create the Initial Project

Open the folder in VS Code.

Create the following file:

`README.md`

Enter:

```markdown
# Student Portal Practice

This project is a simple demonstration of Git branching and merging.

## Project Purpose

To practise managing different development tasks using Git branches.

## Planned Features

- Project introduction
- Student registration
- Student login
```

Save the file.

Stage and commit:

```bash
git add README.md
git commit -m "Create initial student portal project"
```

Check the commit history:

```bash
git log --oneline
```

## 7. Step 4 — Create the First Feature Branch

We will create a branch for student registration.

Run:

```bash
git switch -c feature-registration
```

This command:

1. Creates a branch named `feature-registration`.
2. Switches the working directory to that branch.

Confirm:

```bash
git branch
```

The current branch should be marked with an asterisk.

## 8. Step 5 — Develop the Registration Feature

Create a file named:

`registration.txt`

Enter:

```text
STUDENT REGISTRATION

The registration feature will collect:

1. Student full name.
2. Matriculation number.
3. Email address.
4. Department.

The information will eventually be stored in a database.
```

Save the file.

Check the status:

```bash
git status
```

Stage the file:

```bash
git add registration.txt
```

Inspect the staged changes:

```bash
git diff --staged
```

Commit:

```bash
git commit -m "Add student registration feature notes"
```

The registration work is now recorded on the feature branch.

## 9. Step 6 — Return to the Main Branch

Run:

```bash
git switch main
```

If your repository was initialized with a different initial branch name, use the name displayed by:

```bash
git branch --show-current
```

Now inspect the files:

```bash
dir
```

You should notice that `registration.txt` is not present on `main`.

Why?

Because the registration file was created and committed on `feature-registration`, not on `main`.

This demonstrates branch isolation.

## 10. Step 7 — Create a Second Feature Branch

Create a login branch:

```bash
git switch -c feature-login
```

Create a file:

`login.txt`

Enter:

```text
STUDENT LOGIN

The login feature will allow registered students to access the portal.

The login process will eventually require:

1. Matriculation number.
2. Password.
3. Input validation.
4. Authentication against stored account information.
```

Save the file.

Stage and commit:

```bash
git add login.txt
git commit -m "Add student login feature notes"
```

You now have two feature branches:

- `feature-registration`
- `feature-login`

Each branch contains its own feature work.

## 11. Step 8 — Inspect the Branches

Run:

```bash
git branch
```

You should see:

```text
feature-login
feature-registration
main
```

The asterisk identifies the currently selected branch.

Inspect the history:

```bash
git log --oneline --graph --all
```

This command provides a graphical representation of the commit history across the branches.

Observe how the feature branches relate to the initial project commit.

## 12. Step 9 — Merge the Registration Branch

Switch to the receiving branch:

```bash
git switch main
```

Merge the registration feature:

```bash
git merge feature-registration
```

Inspect the files:

```powershell
dir
```

You should now see `registration.txt` on `main`.

This is because the registration branch was merged into `main`.

## 13. Step 10 — Merge the Login Branch

While still on `main`, run:

```bash
git merge feature-login
```

Inspect the files:

```powershell
dir
```

You should now have:

```text
README.md
registration.txt
login.txt
```

Inspect the commit history:

```bash
git log --oneline --graph --all
```

You have successfully integrated two separate feature branches.

## 14. Step 11 — Practise git diff

We will now examine changes before committing them.

Open `README.md` and add:

```markdown
## Development Status

The registration and login feature notes have been integrated into the project.
```

Save the file.

Run:

```bash
git diff
```

Observe the added lines.

Now stage the changes:

```bash
git add README.md
```

Inspect the staged changes:

```bash
git diff --staged
```

Commit:

```bash
git commit -m "Document integrated project features"
```

## 15. Step 12 — Create a .gitignore File

Create a new file named:

`.gitignore`

Enter:

```gitignore
# Ignore temporary files.
*.tmp

# Ignore application log files.
*.log

# Ignore Windows thumbnail database files.
Thumbs.db

# Ignore Windows desktop configuration files.
desktop.ini

# Ignore local environment configuration.
.env
```

Save the file.

Now create another file:

`debug.log`

Enter:

```text
This is a temporary debugging log.
It should not be included in the Git repository.
```

Save it.

Check the status:

```bash
git status
```

Notice that `debug.log` should not appear among the untracked files.

This is because the `.gitignore` rule `*.log` matches it.

However, `.gitignore` itself should appear as an untracked file until staged.

Stage and commit:

```bash
git add .gitignore
git commit -m "Add Git ignore rules"
```

Check the status again:

```bash
git status
```

The ignored `debug.log` should remain untracked by Git but should still exist on your computer.

## 16. Step 13 — Practise Creating a Merge Conflict

We will deliberately create a conflict to understand how Git handles competing modifications.

### 16.1 Create the initial file

Ensure you are on `main`:

```bash
git switch main
```

Create:

`welcome.txt`

Enter:

```text
Welcome to the Student Portal.
```

Save the file.

Stage and commit:

```bash
git add welcome.txt
git commit -m "Add portal welcome message"
```

### 16.2 Create the first branch

Create a branch:

```bash
git switch -c feature-welcome
```

Open `welcome.txt` and replace its content with:

```text
Welcome to the Student Management Portal.
```

Save the file.

Stage and commit:

```bash
git add welcome.txt
git commit -m "Improve portal welcome message"
```

### 16.3 Return to main

Switch back:

```bash
git switch main
```

Open the same `welcome.txt` file.

Replace its content with:

```text
Welcome to our Student Information System.
```

Save the file.

Stage and commit:

```bash
git add welcome.txt
git commit -m "Update portal welcome message on main"
```

### 16.4 Attempt the merge

Now run:

```bash
git merge feature-welcome
```

Git should report a conflict because both branches modified the same line differently.

The exact terminal message may vary.

### 16.5 Inspect the conflicting file

Open `welcome.txt`.

You should see something similar to:

```text
<<<<<<< HEAD
Welcome to our Student Information System.
=======
Welcome to the Student Management Portal.
>>>>>>> feature-welcome
```

Explanation:

- `HEAD` represents the current branch, which is `main`.
- The upper section contains the version from `main`.
- The lower section contains the incoming version from `feature-welcome`.
- The separator divides the competing versions.

### 16.6 Resolve the conflict

Replace the entire content of `welcome.txt` with:

```text
Welcome to the Student Management and Information System.
```

Save the file.

Make sure that all conflict markers have been removed.

### 16.7 Complete the merge

Run:

```bash
git status
```

Git should indicate that the conflict has been resolved in the working file but still needs to be staged.

Stage the resolved file:

```bash
git add welcome.txt
```

Complete the merge:

```bash
git commit -m "Resolve welcome message merge conflict"
```

Inspect the history:

```bash
git log --oneline --graph --all
```

You should now see the merge recorded in the repository history.

## 17. Step 14 — Final Repository Inspection

Run:

```bash
git branch
```

Inspect the repository status:

```bash
git status
```

Inspect the history:

```bash
git log --oneline --graph --all
```

Inspect all project files:

```powershell
dir
```

Your main branch should contain:

```text
Week1-Day3/
|
|-- .git/
|-- .gitignore
|-- README.md
|-- registration.txt
|-- login.txt
|-- welcome.txt
|-- debug.log
```

Remember:

- `.git` contains Git's internal repository information.
- `.gitignore` contains ignore rules.
- `README.md` documents the project.
- `registration.txt` contains registration feature notes.
- `login.txt` contains login feature notes.
- `welcome.txt` contains the resolved welcome message.
- `debug.log` remains on your computer but is ignored by Git.

## 18. Practical Assessment

Answer the following questions based on what you have done.

1. What is a Git branch?
2. Why did we create separate feature branches?
3. What happened when we switched from `feature-registration` to `main`?
4. What does `git switch -c` do?
5. What is the purpose of `git merge`?
6. Why did we switch to `main` before merging the feature branches?
7. What is the difference between `git diff` and `git diff --staged`?
8. What caused the merge conflict in `welcome.txt`?
9. What do `<<<<<<<`, `=======` and `>>>>>>>` represent?
10. Why did we manually edit the conflicting file?
11. What is the purpose of `.gitignore`?
12. Why was `debug.log` not listed as an ordinary untracked file?
13. Does `.gitignore` delete ignored files from the computer?
14. Can two developers work on different branches of the same project?
15. Why should developers inspect their changes before committing?

## 19. Additional Exercises

Complete these independently after the main practical.

### Exercise A: Create another branch

Create a branch named:

```text
feature-dashboard
```

Add a file called `dashboard.txt`.

Write a short description of the planned student dashboard.

Commit your changes and merge the branch into `main`.

### Exercise B: Rename a branch

Create a branch named:

```text
test-feature
```

Rename it to:

```text
feature-testing
```

Verify the new name using:

```bash
git branch
```

### Exercise C: Delete a branch

After merging `feature-dashboard`, delete the local feature branch:

```bash
git branch -d feature-dashboard
```

Explain why deleting a merged feature branch does not delete its merged changes from `main`.

### Exercise D: Experiment with ignore rules

Add these patterns to `.gitignore`:

```gitignore
*.bak
*.temp
```

Create files named:

- `backup.bak`
- `session.temp`
- `important.txt`

Run:

```bash
git status
```

Identify which files Git ignores and which files it reports.

## 20. Troubleshooting

### Problem 1: Git refuses to switch branches

Possible reason: You have uncommitted changes that would be overwritten.

Inspect:

```bash
git status
```

Safely commit or preserve your work before switching.

### Problem 2: Git reports a merge conflict

Inspect the affected files and:

1. Read both versions.
2. Decide on the correct content.
3. Remove the conflict markers.
4. Save the file.
5. Stage the resolution.
6. Complete the merge.

### Problem 3: A file is still tracked despite .gitignore

Possible reason: The file was already tracked before the ignore rule was introduced.

To stop tracking it while retaining the local copy:

```bash
git rm --cached filename
```

Then commit the change.

### Problem 4: The merge has become confusing

If a merge is still in progress and you want to cancel it:

```bash
git merge --abort
```

Do not run this after completing the merge.

## 21. Expected Output

At the end of this practical, each trainee should have:

- A separate local Git repository.
- A main branch.
- At least two feature branches.
- Several meaningful commits.
- Experience merging branches.
- Experience resolving a deliberate merge conflict.
- A working `.gitignore` file.
- Experience inspecting changes using `git diff`.
- A clear understanding of how Git supports independent development.

## 22. Final Learning Outcome

The trainee should be able to independently create branches, develop features, inspect changes, merge branches and resolve basic conflicts.

The trainee should also understand why branches are important in collaborative software development.

**Connection to our SIWES project:**

As we develop the Student Profile Management System, we will eventually use branches to separate tasks such as registration, authentication, dashboard development and administrative functionality.

The concepts learned here will form the foundation of that collaborative development workflow.

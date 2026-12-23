
# Day 2: Practical — Creating and Managing a Local Git Repository

## 1. Practical Overview

In this session, you will create a small local project and use Git to track its development.

You will practise:

- Checking the Git installation.
- Creating a practice folder.
- Initializing a repository.
- Creating and editing files.
- Checking repository status.
- Staging changes.
- Creating commits.
- Inspecting commit history.
- Comparing file changes.

**Important:** This is a temporary learning exercise. Do not initialize a new repository inside the actual `SIWES_SPMS` project.

## 2. Requirements

- Windows 10 or Windows 11.
- Git installed.
- PowerShell or VS Code terminal.
- VS Code or another text editor.

## 3. Step 1 — Verify Git

Open PowerShell and run:

```powershell
git --version
```

Expected result: Git displays its installed version.

If the command is not recognized, install Git from:

https://git-scm.com/downloads

## 4. Step 2 — Create a Separate Practice Folder

We will create the practice folder outside the SIWES project.

Run:

```powershell
mkdir C:\Git-Practice
```

Move into the folder:

```powershell
cd C:\Git-Practice
```

Create a folder for this practical:

```powershell
mkdir Week1-Day2
```

Enter the folder:

```powershell
cd Week1-Day2
```

Check your current location:

```powershell
Get-Location
```

You should be inside:

```text
C:\Git-Practice\Week1-Day2
```

## 5. Step 3 — Initialize the Repository

Run:

```bash
git init
```

This initializes a new Git repository in the current folder.

Git creates a hidden `.git` directory.

Check the result:

```bash
git status
```

You should see that the repository has no commits yet and that there are no tracked changes.

The exact wording may vary depending on your Git version.

## 6. Step 4 — Configure the Repository Identity

For this isolated practice repository, set a local identity.

Replace the example details with an identity you want to use for this exercise:

```bash
git config --local user.name "Practice Developer"
git config --local user.email "practice@example.com"
```

Inspect the settings:

```bash
git config --show-origin --get user.name
git config --show-origin --get user.email
```

The origin should identify the repository's local `.git/config` file.

These example details are for practice only. They do not need to match a real GitHub account because this exercise is local.

## 7. Step 5 — Create the First Project File

Create a file named:

`README.md`

You can create it using VS Code:

1. Open VS Code.
2. Select File → Open Folder.
3. Open `C:\Git-Practice\Week1-Day2`.
4. Create a new file named `README.md`.
5. Enter the following content:

```markdown
# Git Practice Project

This repository was created as part of the Week 1, Day 2 Git fundamentals practical.

## Purpose

The purpose of this project is to practise basic Git commands.

## Topics

- Repository initialization
- Git status
- Staging changes
- Commits
- Commit history
```

Save the file.

## 8. Step 6 — Check Repository Status

Return to the terminal and run:

```bash
git status
```

You should see `README.md` listed as an untracked file.

Why?

The file exists in the working directory, but Git has not yet been instructed to track it.

## 9. Step 7 — Stage the First File

Run:

```bash
git add README.md
```

Now inspect the status:

```bash
git status
```

The file should now appear under changes to be committed.

This means the file has been staged.

## 10. Step 8 — Create the First Commit

Run:

```bash
git commit -m "Add initial project README"
```

Git records the staged change as the first commit.

Inspect the status:

```bash
git status
```

The working tree should now be clean.

Inspect the commit:

```bash
git log --oneline
```

You should see the first commit and its message.

## 11. Step 9 — Create a Second File

In VS Code, create another file named:

`notes.txt`

Enter:

```text
Git is a distributed version control system.

Git tracks changes to files over time.

A repository stores project history.

The staging area allows selected changes to be prepared for a commit.
```

Save the file.

Check the status:

```bash
git status
```

The new file should be untracked.

Stage it:

```bash
git add notes.txt
```

Commit it:

```bash
git commit -m "Add introductory Git notes"
```

Inspect the history:

```bash
git log --oneline
```

You should now see at least two commits.

## 12. Step 10 — Modify an Existing File

Open `notes.txt` and add the following line:

```text
Git commits provide a record of project changes.
```

Save the file.

Run:

```bash
git status
```

The file should appear as modified.

This is because Git is comparing the current file with the version recorded in the latest commit.

## 13. Step 11 — Inspect the Difference

Run:

```bash
git diff
```

Git displays the changes that have not yet been staged.

You should see the newly added line.

The `+` symbol indicates an added line in the displayed difference.

Now stage the change:

```bash
git add notes.txt
```

Inspect the staged difference:

```bash
git diff --staged
```

The change should now appear in the staged difference.

## 14. Step 12 — Commit the Modification

Run:

```bash
git commit -m "Expand introductory Git notes"
```

Inspect the history:

```bash
git log --oneline
```

You should now have at least three commits.

Check the final status:

```bash
git status
```

The working tree should be clean.

## 15. Step 13 — Inspect Commit Details

Run:

```bash
git log
```

Observe the information displayed for each commit.

You can also inspect the latest commit's author and committer:

```bash
git log -1 --format="Author: %an <%ae>%nCommitter: %cn <%ce>"
```

Remember:

- The author is the person credited with originally creating the change.
- The committer is the person who applied the commit to the repository history.

They are often the same person, but they can be different.

## 16. Complete Command Sequence

The following is a reference sequence for the practical. It assumes you have already created the files at the appropriate stages.

```powershell
mkdir C:\Git-Practice
cd C:\Git-Practice
mkdir Week1-Day2
cd Week1-Day2

git init

git config --local user.name "Practice Developer"
git config --local user.email "practice@example.com"

git status

git add README.md
git commit -m "Add initial project README"

git add notes.txt
git commit -m "Add introductory Git notes"

git status
git diff

git add notes.txt
git diff --staged
git commit -m "Expand introductory Git notes"

git log --oneline
git status
```

Do not blindly run the entire sequence at once. Create and edit the files at the indicated stages so that you can observe the changes in Git.

## 17. Practical Exercises

### Exercise 1: Repository initialization

1. What does `git init` do?
2. What is the purpose of the `.git` directory?
3. Can Git track changes without a remote GitHub repository?

### Exercise 2: File tracking

1. Create a new file named `exercise.txt`.
2. Run `git status`.
3. Stage the file.
4. Run `git status` again.
5. Commit the file with a meaningful message.

Explain the difference between the file's status before and after staging.

### Exercise 3: Change tracking

1. Modify `exercise.txt`.
2. Run `git diff`.
3. Stage the changes.
4. Run `git diff --staged`.
5. Commit the changes.

Explain what you observed.

### Exercise 4: Commit history

Run:

```bash
git log --oneline
```

Answer:

1. How many commits have you created?
2. What information does each entry show?
3. Why is a meaningful commit message important?

### Exercise 5: Configuration

Run:

```bash
git config --list
```

Then run:

```bash
git config --show-origin --get user.name
git config --show-origin --get user.email
```

Answer:

1. What username is configured?
2. What email is configured?
3. Where did each value come from?
4. What is the difference between global and local configuration?

## 18. Troubleshooting

### Problem: `git` is not recognized

**Possible cause:** Git is not installed or its executable directory is not available in the terminal's PATH.

**Solution:** Install Git and reopen PowerShell or VS Code.

### Problem: `nothing to commit, working tree clean`

**Possible cause:** There are no new changes to commit, or the intended changes were already committed.

**Solution:** Run `git status` and confirm that you have actually modified or created a file.

### Problem: Git says an identity is unknown

**Possible cause:** Git does not have an effective username or email configured.

**Solution:** Configure the identity:

```bash
git config --local user.name "Your Name"
git config --local user.email "your-email@example.com"
```

### Problem: The wrong files are staged

**Solution:** Inspect the staged changes:

```bash
git diff --staged
```

If you need to unstage a file without deleting it:

```bash
git restore --staged filename
```

This removes the file from the staging area but preserves its working-directory changes.

## 19. Final Assessment Questions

1. Define version control.
2. Explain why Git is described as a distributed version control system.
3. What is the difference between the working directory and staging area?
4. What happens when you run `git add`?
5. What happens when you run `git commit`?
6. Explain the purpose of `git status`.
7. Explain the purpose of `git diff`.
8. What is the difference between `git log` and `git status`?
9. What is the purpose of Git configuration?
10. Explain the difference between local and global Git configuration.
11. Why should developers avoid vague commit messages?
12. Why did we use a separate practice repository instead of initializing a new repository inside `SIWES_SPMS`?

## 20. Expected Output

At the end of this practical, each trainee should have:

- A separate local Git repository.
- A `README.md` file.
- A `notes.txt` file.
- At least three meaningful commits.
- Experience staging and committing changes.
- Experience inspecting repository status and differences.
- Experience viewing commit history.
- An understanding of local Git configuration.

**Completion standard:** A trainee should be able to explain and demonstrate the basic Git workflow without simply copying commands.

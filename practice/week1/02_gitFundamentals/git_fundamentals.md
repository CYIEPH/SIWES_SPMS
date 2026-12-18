
# Day 2: Git Fundamentals — Concepts and Command Reference

## 1. Introduction

Git is a distributed version control system used to track changes in files and coordinate development work.

It allows developers to:
- Record changes made to project files.
- Return to earlier versions of a project.
- Work on different features independently.
- Compare changes between versions.
- Collaborate with other developers.
- Maintain a history of project development.

Git is commonly used with GitHub, GitLab and other Git hosting platforms.

**Git and GitHub are not the same thing.**

- Git is the version control software installed on a computer.
- GitHub is an online platform that hosts Git repositories and provides collaboration features.

Git can be used without GitHub. A local Git repository does not require an internet connection.

## 2. What Is Version Control?

Version control is a system for recording and managing changes made to files over time.

Consider a developer working on a student registration application.

The developer may:
1. Create a registration form.
2. Add validation.
3. Fix an error.
4. Improve the page design.
5. Add database functionality.

Without version control, the developer may save many confusing copies:

- `registration-old.php`
- `registration-new.php`
- `registration-final.php`
- `registration-final-2.php`

This approach quickly becomes difficult to manage.

With Git, the developer can record meaningful changes in a repository and inspect the project's history when necessary.

### Benefits of version control

1. **Change tracking:** Records changes made to project files.
2. **History:** Provides a record of previous commits.
3. **Recovery:** Allows developers to restore or recover earlier work.
4. **Collaboration:** Supports coordinated work among developers.
5. **Experimentation:** Allows developers to work on separate branches.
6. **Accountability:** Records commit authorship and timestamps.

## 3. Types of Version Control Systems

### 3.1 Local Version Control

A local version control system stores version history on a single computer.

It can help an individual track changes, but it does not inherently provide the same distributed collaboration model as Git.

### 3.2 Centralized Version Control

A centralized version control system uses a central server to store the main version history.

Developers connect to that server to obtain files and submit changes.

Examples include older Subversion (SVN) workflows and other centralized systems.

### 3.3 Distributed Version Control

A distributed version control system gives each developer a local repository containing the project's history.

Developers can commit and inspect history locally. They can later exchange changes with other repositories.

Git is a distributed version control system.

### Comparison

| Type | Where history is stored | Main characteristic |
|---|---|---|
| Local | On one computer | Local tracking of changes |
| Centralized | Primarily on a central server | Developers coordinate through a central repository |
| Distributed | In multiple local repositories | Each clone has its own repository history |

## 4. Understanding Git's Main Components

To understand Git, you must understand the stages through which changes pass.

### 4.1 Working Directory

The working directory is the folder containing the project files you are currently working on.

When you create, edit or delete files, you are changing the working directory.

Example:

```text
Git-Practice/
├── README.md
└── notes.txt
```

If you edit `notes.txt`, the change first exists in your working directory.

### 4.2 Staging Area

The staging area is where you select changes that you want to include in your next commit.

The command `git add` places selected changes into the staging area.

For example:

```bash
git add README.md
```

This stages changes to `README.md`.

Staging allows you to choose which changes belong in a particular commit.

### 4.3 Local Repository

The local repository is the Git database that stores committed project history and related repository information.

The `.git` directory contains the repository's internal data and configuration.

A normal Git repository includes a working directory and a `.git` directory.

### 4.4 Commit

A commit is a recorded snapshot of the staged changes.

The command `git commit` creates a new commit.

Example:

```bash
git commit -m "Add project introduction"
```

A commit normally includes:
- A unique commit identifier (hash).
- An author identity.
- A committer identity.
- A date.
- A commit message.
- A reference to the project's preceding history.
- The recorded changes.

A commit is not the same as pushing. A commit is created locally; pushing transfers commits to a remote repository.

## 5. The Basic Git Workflow

The fundamental Git workflow can be represented as:

```text
Create or edit files
        |
        v
Working Directory
        |
        | git add
        v
Staging Area
        |
        | git commit
        v
Local Repository
        |
        | git push (when a remote is configured)
        v
Remote Repository
```

The first three stages can be used entirely offline.

## 6. Installing and Verifying Git

Before using Git, verify that it is installed.

Open PowerShell or the VS Code terminal and run:

```bash
git --version
```

This displays the installed Git version.

If Git is not installed, download it from:

https://git-scm.com/downloads

Follow the installation instructions for your operating system.

After installation, open a new terminal and run:

```bash
git --version
```

A successful result should display a version number.

## 7. Git Configuration

Git needs an identity to associate with commits.

Two commonly configured values are:

- `user.name`
- `user.email`

### 7.1 Configure the global identity

A global configuration applies to repositories belonging to the current operating-system user unless a repository-level setting overrides it.

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

### 7.2 Configure a local repository identity

A local configuration applies only to the repository where the command is executed.

First, enter the repository folder:

```bash
cd path/to/repository
```

Then run:

```bash
git config --local user.name "Your Name"
git config --local user.email "your-email@example.com"
```

Local configuration takes precedence over global configuration for that repository.

This is useful when a developer uses different GitHub identities for different projects.

### 7.3 View configuration

Show all effective configuration values:

```bash
git config --list
```

Check the effective username:

```bash
git config user.name
```

Check the effective email:

```bash
git config user.email
```

Show where a particular value comes from:

```bash
git config --show-origin --get user.name
git config --show-origin --get user.email
```

The origin may be a system, global or local configuration file.

### Important distinction: Commit identity and authentication

Git commit identity and GitHub authentication are separate.

- `user.name` and `user.email` are recorded in commit metadata.
- Authentication determines which account is permitted to communicate with a remote hosting service.

Changing the commit email does not automatically change the GitHub account used to authenticate a push.

For GitHub to associate a commit with an account, the commit's author email must be an email address verified and associated with that account, subject to GitHub's attribution rules.

## 8. Essential Git Commands

### 8.1 `git init`

Initializes a new Git repository in the current directory.

```bash
git init
```

Git creates a hidden `.git` directory to store repository data.

### 8.2 `git status`

Displays the current state of the working directory and staging area.

```bash
git status
```

It helps you identify:
- Untracked files.
- Modified files.
- Staged changes.
- Whether the working tree is clean.

### 8.3 `git add`

Stages changes for the next commit.

Stage one file:

```bash
git add README.md
```

Stage multiple files:

```bash
git add README.md notes.txt
```

Stage all changes in the current directory and its subdirectories:

```bash
git add .
```

Use `git status` before committing to check what you have staged.

### 8.4 `git commit`

Records staged changes in the local repository.

```bash
git commit -m "Describe the changes"
```

The text after `-m` is the commit message.

### 8.5 `git log`

Displays the commit history.

```bash
git log
```

A compact version:

```bash
git log --oneline
```

Display the latest commit's author and committer:

```bash
git log -1 --format="Author: %an <%ae>%nCommitter: %cn <%ce>"
```

### 8.6 `git diff`

Displays changes that have not yet been staged.

```bash
git diff
```

To inspect staged changes:

```bash
git diff --staged
```

### 8.7 `git help`

Displays help for Git commands.

```bash
git help status
```

You can also use:

```bash
git status --help
```

## 9. Understanding Important Git File States

A file in a Git working directory may be:

### Untracked

A file that Git knows exists in the working directory but has not yet been added to version control.

### Modified

A tracked file whose contents have changed since the last commit.

### Staged

A change selected for inclusion in the next commit.

### Committed

A change that has been recorded in the repository's history.

### Clean

A working tree with no uncommitted changes.

These states are important because Git does not automatically include every change in a commit.

## 10. Git Command Summary

| Command | Purpose |
|---|---|
| `git --version` | Check the installed Git version |
| `git init` | Initialize a repository |
| `git status` | Inspect repository status |
| `git add filename` | Stage a particular file |
| `git add .` | Stage changes under the current directory |
| `git commit -m "message"` | Record staged changes |
| `git log` | Display commit history |
| `git log --oneline` | Display compact commit history |
| `git diff` | Inspect unstaged changes |
| `git diff --staged` | Inspect staged changes |
| `git config --list` | Display configuration |
| `git config user.name` | Display effective username |
| `git config user.email` | Display effective email |
| `git help command` | Display command help |

## 11. Common Beginner Mistakes

### Mistake 1: Forgetting to stage changes

Running `git commit` without staging the intended changes may produce a message indicating there is nothing to commit.

**Solution:** Run `git status`, then use `git add`.

### Mistake 2: Using unclear commit messages

Messages such as `update`, `test` or `changes` do not explain the purpose of the commit.

**Solution:** Use meaningful messages such as:

```bash
git commit -m "Add student registration notes"
```

### Mistake 3: Confusing commit with push

A commit records changes locally. A push sends commits to a remote repository.

**Solution:** Learn the difference before using remote commands in Day 4.

### Mistake 4: Running Git commands in the wrong folder

Git commands operate relative to the current directory and repository.

**Solution:** Check your location before running commands:

```bash
pwd
```

In Windows PowerShell, you can also use:

```powershell
Get-Location
```

### Mistake 5: Initializing a repository inside another repository

Creating a new Git repository inside an existing project can create confusing nested repository structures.

**Solution:** Use a separate practice folder for Day 2.

## 12. Knowledge Check

1. What is version control?
2. What is the difference between centralized and distributed version control?
3. What is Git?
4. How is Git different from GitHub?
5. What is a working directory?
6. What is the staging area?
7. What is a commit?
8. Explain the difference between `git add` and `git commit`.
9. What is the purpose of `git status`?
10. What information does `git log` display?
11. What is the difference between global and local Git configuration?
12. Why are commit identity and remote authentication different?

## 13. Expected Learning Outcome

By the end of this session, a trainee should be able to:

- Explain version control and its importance.
- Describe Git as a distributed version control system.
- Explain the working directory, staging area and local repository.
- Install or verify Git.
- Configure a Git identity.
- Initialize a local repository.
- Stage and commit changes.
- Inspect repository status and commit history.
- Explain the basic Git workflow.

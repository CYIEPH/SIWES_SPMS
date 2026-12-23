
# Day 3: Git Workflow and Branches

## 1. Introduction

In Day 2, we learned how to initialize a Git repository, create files, stage changes and record commits.

However, real software development involves more than creating commits on a single branch.

Developers frequently work on different features, fix bugs, experiment with improvements and collaborate with other developers.

Git provides tools that make these activities manageable.

In this session, we will study the Git workflow, differences between files, branches, merging, merge conflicts and the use of `.gitignore`.

## 2. Learning Objectives

By the end of this session, a trainee should be able to:

1. Explain the Git workflow.
2. Understand the relationship between the working directory, staging area and repository.
3. Inspect changes using `git diff`.
4. Explain what a Git branch is.
5. Create, rename and switch branches.
6. Understand how branches support independent development.
7. Merge one branch into another.
8. Identify and resolve basic merge conflicts.
9. Create and configure a `.gitignore` file.
10. Apply basic Git workflow practices in a software project.

## 3. Understanding the Git Workflow

A Git workflow describes how developers manage changes to files and record those changes in a repository.

The basic workflow is:

1. Modify or create project files.
2. Inspect the changes.
3. Stage the changes.
4. Commit the changes.
5. Repeat as development continues.

The process can be represented as:

```text
        Create or modify files
                  |
                  v
          Working Directory
                  |
                  | git diff
                  v
          Inspect the changes
                  |
                  | git add
                  v
             Staging Area
                  |
                  | git diff --staged
                  v
          Inspect staged changes
                  |
                  | git commit
                  v
           Local Repository
                  |
                  v
            Commit History
```

### 3.1 Working Directory

The working directory is the project folder where files are created, modified and deleted.

For example, consider this project:

```text
student-profile-system/
|
|-- index.php
|-- login.php
|-- register.php
|-- style.css
|
```

When a developer modifies `login.php`, the modification first exists in the working directory.

Git can detect the modification when the developer checks the repository status.

### 3.2 Staging Area

The staging area is where developers select changes to include in the next commit.

For example:

```bash
git add login.php
```

This stages changes to `login.php`.

It does not automatically stage changes to other files.

To stage all changes under the current directory:

```bash
git add .
```

The staging area gives developers control over what goes into each commit.

### 3.3 Local Repository

The local repository stores committed changes and the history of the project.

A commit records a snapshot of the staged changes.

Example:

```bash
git commit -m "Improve login form validation"
```

## 4. Inspecting Changes with git diff

The `git diff` command displays differences between versions of files.

It helps developers understand what has changed before staging or committing.

### 4.1 Inspect unstaged changes

```bash
git diff
```

Displays changes in tracked files that have not yet been staged.

### 4.2 Inspect staged changes

```bash
git diff --staged
```

Displays changes that have been staged but not yet committed.

### 4.3 Compare two branches

```bash
git diff main feature-login
```

Displays differences between the two branches.

### 4.4 Understanding diff symbols

A typical Git difference may look like:

```diff
- echo "Welcome";
+ echo "Welcome to the system";
```

The symbols mean:

- `-` represents a line removed from the earlier version.
- `+` represents a line added in the newer version.

The purpose of reviewing differences is to understand exactly what will be recorded in a commit.

## 5. Understanding Git Branches

A branch is an independent line of development in a Git repository.

Branches allow developers to work on features or corrections without immediately changing the main development line.

Consider a student profile management system.

The project may have:

- A main branch containing the stable project.
- A login branch for login functionality.
- A registration branch for registration functionality.
- A dashboard branch for dashboard development.

Illustration:

```text
                  main
                    |
          Initial project commit
                    |
             ---------------
             |             |
          login        registration
             |             |
       Login feature   Registration
             |             |
             ---------------
                    |
               Integration
```

This illustration represents the idea of independent development. Actual Git history and merge relationships may have a more complex structure.

### 5.1 Why branches are important

Branches provide several advantages:

1. **Isolation:** Developers can work on features without directly changing the main branch.
2. **Organization:** Each branch can represent a particular feature or task.
3. **Experimentation:** Developers can test ideas without disturbing stable code.
4. **Collaboration:** Different developers can work on separate branches.
5. **Code review:** Changes can be reviewed before they are integrated.
6. **Bug fixing:** A developer can work on a correction independently.

## 6. The Main Branch

The main branch is commonly used as the primary development branch of a repository.

It is usually named:

```text
main
```

Older Git repositories may use:

```text
master
```

The name does not make a branch automatically stable or protected. That depends on the project's development rules.

A team may decide that only reviewed and tested changes should be merged into `main`.

## 7. Essential Branch Commands

### 7.1 Display existing branches

```bash
git branch
```

Lists local branches.

The current branch is marked with an asterisk (*).

### 7.2 Create a branch

```bash
git branch feature-login
```

Creates a branch called `feature-login`.

This command creates the branch but does not switch to it.

### 7.3 Switch to an existing branch

```bash
git switch feature-login
```

Moves the working directory to the specified branch.

### 7.4 Create and switch to a branch

```bash
git switch -c feature-registration
```

This creates the branch and switches to it.

The older command is:

```bash
git checkout -b feature-registration
```

For new learning and modern Git usage, prefer `git switch` for branch operations.

### 7.5 Rename a branch

To rename the current branch:

```bash
git branch -m new-branch-name
```

### 7.6 Delete a branch

```bash
git branch -d feature-login
```

Deletes a local branch if Git considers it safe to delete.

To force deletion:

```bash
git branch -D feature-login
```

Be careful: force deletion can discard an unmerged branch's unique commits from your normal branch references.

### 7.7 Display the current branch

```bash
git branch --show-current
```

Displays the name of the currently checked-out branch.

## 8. Switching Between Branches

When developers switch branches, Git updates the working directory to reflect the selected branch.

Example:

```bash
git switch main
```

This switches to `main`.

Then:

```bash
git switch feature-login
```

This returns to the login feature branch.

**Important:** Git may prevent a branch switch if uncommitted changes would be overwritten. Commit, stage and safely preserve your work before switching.

Never assume that switching branches automatically saves unfinished changes.

## 9. Understanding Git Merge

Merging is the process of combining changes from one branch into another.

For example, suppose a developer has:

- `main`
- `feature-login`

The login functionality is developed on `feature-login`.

When it is ready, the developer can integrate it into `main`.

### 9.1 Basic merging process

First, switch to the branch that should receive the changes:

```bash
git switch main
```

Then merge the feature branch:

```bash
git merge feature-login
```

This asks Git to integrate the changes from `feature-login` into `main`.

The branch being merged into is the current branch.

### 9.2 Fast-forward merge

A fast-forward merge occurs when the receiving branch has not moved forward independently since the feature branch was created.

Git can simply move the receiving branch pointer forward to include the newer commits.

### 9.3 Three-way merge

A three-way merge is used when both branches have developed independently.

Git considers:

1. The common ancestor.
2. The current receiving branch.
3. The branch being merged.

Git uses these versions to combine changes.

If the changes can be combined automatically, the merge succeeds.

If conflicting changes cannot be reconciled automatically, Git reports a merge conflict.

## 10. Understanding Merge Conflicts

A merge conflict occurs when Git cannot automatically determine how to combine changes from different branches.

For example:

The `main` branch contains:

```text
Welcome to the Student Portal.
```

The `feature-login` branch contains:

```text
Welcome to the Student Management Portal.
```

If both branches modify the same line differently, Git may be unable to select the intended final content.

### 10.1 Conflict markers

Git may place markers inside the affected file:

```text
<<<<<<< HEAD
Welcome to the Student Portal.
=======
Welcome to the Student Management Portal.
>>>>>>> feature-login
```

These markers identify the conflicting sections.

- `<<<<<<< HEAD` begins the content from the current branch.
- `=======` separates the competing versions.
- `>>>>>>> feature-login` identifies the incoming branch's section.

### 10.2 Resolving a merge conflict

To resolve the conflict:

1. Open the affected file.
2. Read both versions.
3. Decide what the final content should be.
4. Edit the file manually.
5. Remove all conflict markers.
6. Save the file.
7. Stage the resolved file.
8. Complete the merge commit if Git requires it.

Example of a manually resolved result:

```text
Welcome to the Student Management Portal.
```

Then run:

```bash
git add filename
```

If you are completing a merge:

```bash
git commit
```

Git may automatically prepare a merge commit message.

**Important:** Do not simply delete one side of a conflict without understanding the changes. The objective is to preserve the correct functionality.

### 10.3 Abort a merge

If a merge is in progress and you want to cancel it:

```bash
git merge --abort
```

This attempts to restore the pre-merge state.

Use it before manually resolving or completing the merge.

## 11. Understanding the .gitignore File

A `.gitignore` file tells Git which untracked files and directories it should ignore.

This is useful because software projects often generate temporary files, environment-specific files and sensitive configuration files that should not be committed.

Examples include:

- Temporary files.
- Log files.
- Cache directories.
- Local environment configuration.
- Dependency folders.
- Editor-specific temporary files.

### 11.1 Example .gitignore

```gitignore
# Ignore environment configuration containing local settings.
.env

# Ignore application log files.
*.log

# Ignore temporary files.
*.tmp

# Ignore Windows temporary files.
Thumbs.db
desktop.ini

# Ignore VS Code workspace settings.
.vscode/

# Ignore dependency directories commonly generated by npm.
node_modules/

# Ignore generated cache directories.
cache/
```

### 11.2 Common .gitignore patterns

| Pattern | Meaning |
|---|---|
| `*.log` | Ignore files ending in .log |
| `*.tmp` | Ignore files ending in .tmp |
| `.env` | Ignore a file named .env |
| `node_modules/` | Ignore the node_modules directory |
| `cache/` | Ignore the cache directory |
| `*.txt` | Ignore all files ending in .txt |
| `!important.txt` | Do not ignore important.txt if a broader pattern ignores it |

Patterns are interpreted relative to the `.gitignore` file, subject to Git's pattern rules.

### 11.3 Important limitation

A `.gitignore` file does not automatically remove files that are already tracked by Git.

If a file has already been committed, adding it to `.gitignore` will not stop Git from tracking it.

To stop tracking a file while keeping it on your computer:

```bash
git rm --cached filename
```

For a directory:

```bash
git rm -r --cached directory-name
```

Then commit the resulting change.

### 11.4 Security reminder

Never commit passwords, API keys, database credentials or private tokens.

A `.gitignore` file can help prevent accidental tracking of local configuration files, but it is not a complete security mechanism.

If a secret has already been committed or pushed, simply adding it to `.gitignore` does not remove it from the repository's history. The exposed secret should be revoked or rotated.

## 12. Recommended Git Workflow for Feature Development

A simple feature-development workflow can be represented as:

```text
Start with main
      |
      v
Create feature branch
      |
      v
Develop the feature
      |
      v
Inspect changes
      |
      v
Stage changes
      |
      v
Commit changes
      |
      v
Switch to main
      |
      v
Merge feature branch
      |
      v
Test integrated project
      |
      v
Continue development
```

Example commands:

```bash
git switch main

git switch -c feature-student-registration

# Create or modify project files.

git status
git diff

git add .
git diff --staged

git commit -m "Add student registration feature"

git switch main

git merge feature-student-registration
```

This is a simplified local workflow. Collaborative teams may add pull requests, automated testing and review requirements before merging.

## 13. Git Best Practices

1. Use meaningful branch names.
2. Keep commits focused on related changes.
3. Write descriptive commit messages.
4. Inspect changes before staging.
5. Avoid committing unnecessary temporary files.
6. Use `.gitignore` appropriately.
7. Test changes before merging.
8. Resolve merge conflicts carefully.
9. Avoid developing every feature directly on the main branch.
10. Keep project documentation updated.

### Examples of useful branch names

```text
feature-login
feature-registration
feature-dashboard
bugfix-login-validation
docs-project-setup
```

### Examples of useful commit messages

```text
Add student registration form
Fix login validation error
Update database documentation
Improve dashboard navigation
```

## 14. Knowledge Check

1. What is a Git workflow?
2. What is the purpose of `git diff`?
3. Explain the difference between `git diff` and `git diff --staged`.
4. What is a branch?
5. Why do developers use branches?
6. What is the difference between `git branch` and `git switch`?
7. Explain the purpose of `git switch -c`.
8. What is merging?
9. What is a fast-forward merge?
10. What is a three-way merge?
11. What causes a merge conflict?
12. Explain the meaning of Git conflict markers.
13. How can a developer resolve a merge conflict?
14. What is the purpose of `.gitignore`?
15. Does `.gitignore` automatically stop Git from tracking files already committed?
16. Why should passwords and API keys never be committed?

## 15. Expected Learning Outcomes

A trainee who successfully completes this session should be able to:

- Explain and demonstrate the Git workflow.
- Inspect unstaged and staged changes.
- Create and switch branches.
- Understand how independent development works.
- Merge branches.
- Recognize and resolve basic merge conflicts.
- Create and use a `.gitignore` file.
- Apply sensible Git development practices.

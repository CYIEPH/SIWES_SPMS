
# Day 5 Practical: Repository Management and Development Environment

## 1. Practical Overview

### Objective

This practical exercise will help you apply repository-management principles to an actual software project.

Unlike the previous exercises, we will work directly inside our existing SIWES_SPMS repository.

We will:

1. Inspect the existing repository.
2. Examine its current directory structure.
3. Create a .gitignore file.
4. Organize project documentation.
5. Document the development environment.
6. Document the repository structure.
7. Review the files before committing.
8. Commit and push the changes to GitHub.

### Important Information

Our main project directory is:

`C:\xampp\htdocs\SIWES_SPMS`

We already have:

- .git/
- LICENSE
- README.md
- practice/

Do not delete or overwrite these existing files.

We will add new files to the existing repository.

## 2. Inspect the Existing Repository

Open the SIWES_SPMS folder in Visual Studio Code.

Open the integrated terminal.

Confirm your current location:

```powershell
Get-Location
```

Expected location:

```text
C:\xampp\htdocs\SIWES_SPMS
```

Inspect the directory:

```powershell
Get-ChildItem -Force
```

The `-Force` parameter allows PowerShell to display hidden items such as the .git directory.

Check Git status:

```bash
git status
```

Inspect the current branch:

```bash
git branch --show-current
```

Inspect the remote repository:

```bash
git remote -v
```

### Observation

Take note of the following:

1. Which branch are you currently using?
2. What is the name of the remote?
3. Is your working directory clean?
4. Which files and directories currently exist?
5. Why is the .git directory important?

Do not make changes until you understand the current state of the repository.

## 3. Create the .gitignore File

### Purpose

A .gitignore file prevents specified untracked files from being added to Git accidentally.

For our PHP project, we need to exclude certain local and generated files.

### Location

Create the file directly inside the main project directory:

`C:\xampp\htdocs\SIWES_SPMS\.gitignore`

The file must be named exactly:

`.gitignore`

Do not name it `gitignore.txt`.

### Complete File Content

Copy and paste:

```gitignore
# =====================================================
# SIWES SPMS - GIT IGNORE CONFIGURATION
# =====================================================
#
# This file tells Git which untracked files and
# directories should be ignored.
#
# Ignored files remain on the local computer.
# Git simply avoids adding them to version control.
#
# =====================================================


# -----------------------------------------------------
# 1. ENVIRONMENT AND SECRET CONFIGURATION
# -----------------------------------------------------

# Ignore the local environment configuration file.
# It may contain database passwords and other secrets.
.env

# Ignore environment-specific variations.
.env.*

# Allow the example environment template to be tracked.
!.env.example


# -----------------------------------------------------
# 2. PHP DEPENDENCIES
# -----------------------------------------------------

# Composer installs third-party PHP packages here.
# These packages can normally be installed again
# using the project's Composer dependency files.
vendor/


# -----------------------------------------------------
# 3. JAVASCRIPT DEPENDENCIES
# -----------------------------------------------------

# Ignore packages installed through npm.
node_modules/


# -----------------------------------------------------
# 4. GENERATED LOGS
# -----------------------------------------------------

# Ignore files ending with .log.
*.log

# Ignore temporary application logs.
logs/

# Ignore generated log storage.
storage/logs/


# -----------------------------------------------------
# 5. TEMPORARY FILES
# -----------------------------------------------------

# Ignore common temporary files.
*.tmp
*.temp
*.bak
*.swp
*.swo

# Ignore operating-system temporary directories.
tmp/
temp/


# -----------------------------------------------------
# 6. WINDOWS SYSTEM FILES
# -----------------------------------------------------

# Windows folder view configuration.
Desktop.ini

# Windows thumbnail database.
Thumbs.db

# Windows recycle-bin metadata.
$RECYCLE.BIN/


# -----------------------------------------------------
# 7. MACOS SYSTEM FILES
# -----------------------------------------------------

.DS_Store
.AppleDouble
.LSOverride


# -----------------------------------------------------
# 8. VISUAL STUDIO CODE
# -----------------------------------------------------

# Ignore VS Code log files.
.vscode/*.log

# Ignore VS Code workspace storage.
.vscode/.history/


# -----------------------------------------------------
# 9. IDE AND EDITOR TEMPORARY FILES
# -----------------------------------------------------

.idea/
*.sublime-workspace


# -----------------------------------------------------
# 10. GENERATED PHP DOCUMENTATION
# -----------------------------------------------------

# Ignore generated documentation output.
phpdoc/


# -----------------------------------------------------
# END OF CONFIGURATION
# -----------------------------------------------------
```

### Understanding the Configuration

Notice the following:

- `.env` excludes local environment configuration.
- `vendor/` excludes Composer-installed dependencies.
- `node_modules/` excludes npm-installed dependencies.
- `*.log` excludes files with the `.log` extension.
- `Thumbs.db` excludes a Windows-generated file.
- `.vscode/*.log` excludes VS Code log files.

The following line is especially important:

```gitignore
!.env.example
```

The exclamation mark negates an ignore rule.

It tells Git to allow `.env.example` even though the `.env.*` pattern ignores environment-specific files.

### Verify the File

Run:

```bash
git status
```

The `.gitignore` file should appear as an untracked file.

At this point, do not create an actual `.env` file containing credentials.

We will handle application configuration when we reach the appropriate implementation stage.

## 4. Create the Documentation Directory

### Purpose

A software project should not depend entirely on its README file for every explanation.

As projects become larger, additional documentation becomes necessary.

We will create a `docs` directory to store project documentation.

### Location

Inside the main project directory, create:

```text
docs/
```

Your structure should now resemble:

```text
SIWES_SPMS/
│
├── .git/
├── practice/
├── docs/
├── .gitignore
├── LICENSE
└── README.md
```

Do not move the existing README or LICENSE files.

## 5. Create the Development Environment Documentation

### File Name

`DEVELOPMENT-ENVIRONMENT.md`

### File Type

Markdown document.

### Location

`SIWES_SPMS/docs/DEVELOPMENT-ENVIRONMENT.md`

### Complete File Content

```markdown
# Development Environment

## 1. Introduction

This document describes the development environment used
for the Student Profile Management System (SIWES_SPMS).

It identifies the operating system, development tools,
software dependencies, and services required for local
development.

The purpose is to help developers understand the tools
used by the project and prepare their own development
environments.

## 2. Operating System

The current development environment uses:

- Operating System: Microsoft Windows
- Development Environment: Local computer
- Project Hosting Directory: XAMPP htdocs

## 3. Development Tools

### Visual Studio Code

Visual Studio Code is used as the primary source-code
editor.

It provides facilities for:

- Writing and editing source code.
- Managing project files.
- Using the integrated terminal.
- Working with Git.
- Installing development extensions.

### Git

Git is the version control system used to track changes
within the project.

It supports:

- Version history.
- Branch management.
- Commit management.
- Collaboration.
- Change tracking.

### GitHub

GitHub hosts the remote repository.

It is used for:

- Remote code storage.
- Collaboration.
- Repository management.
- Pull requests.
- Code review.

## 4. Local Server Environment

XAMPP is used as the local development stack.

The project is stored inside:

C:\xampp\htdocs\SIWES_SPMS

The main components used include:

### Apache

Apache provides the local web server responsible for
receiving HTTP requests and serving the application.

### PHP

PHP is the server-side programming language intended
for application development.

### MySQL-Compatible Database Server

The database service supplied by the installed XAMPP
distribution is used for database development.

The specific server version should be verified locally.

### phpMyAdmin

phpMyAdmin provides a browser-based interface for
managing databases.

## 5. Browser

A modern web browser is required to access and test
the locally hosted application.

Example local address:

http://localhost/SIWES_SPMS/

This address will become useful when the application
implementation is ready.

## 6. Project Development Technologies

The intended technologies include:

- HTML
- CSS
- JavaScript
- PHP
- MySQL

These technologies will be introduced and used during
the application implementation stages.

## 7. Environment Preparation

Before working on the application, developers should:

1. Install XAMPP.
2. Install Git.
3. Install Visual Studio Code.
4. Install a modern web browser.
5. Clone the project repository.
6. Open the project folder in Visual Studio Code.
7. Start Apache and the database service when required.
8. Verify the local development environment.

## 8. Version Information

The actual installed versions should be recorded
when they are verified.

Useful commands include:

Git:

git --version

PHP:

php --version

Composer:

composer --version

Node.js, if required:

node --version

npm:

npm --version

Do not record an assumed version as an installed version.

## 9. Security Considerations

Developers must:

- Avoid committing passwords.
- Protect database credentials.
- Avoid exposing private access tokens.
- Keep local environment files out of version control.
- Use separate development and production credentials.
- Review files before committing changes.

## 10. Conclusion

This document provides a general description of the
development environment used for SIWES_SPMS.

It should be updated whenever the project's tools,
requirements, or development environment change.
```

### Important Observation

This document describes the intended development environment.

It does not mean that every listed technology has already been installed, configured, or integrated into the application.

For example, Composer and Node.js versions must only be recorded after verifying their installation.

## 6. Create the Repository Structure Documentation

### File Name

`REPOSITORY-STRUCTURE.md`

### File Type

Markdown document.

### Location

`SIWES_SPMS/docs/REPOSITORY-STRUCTURE.md`

### Complete File Content

```markdown
# Repository Structure

## 1. Introduction

This document describes the organization of the
SIWES_SPMS repository.

Its purpose is to explain the role of important
directories and files and establish a clear
organizational approach for project development.

## 2. Current Repository Structure

The repository currently contains the following
important items:

SIWES_SPMS/
|
|-- .git/
|-- practice/
|-- docs/
|-- .gitignore
|-- LICENSE
|-- README.md

Additional application directories and files will
be introduced as development progresses.

## 3. Directory Descriptions

### .git/

This is the internal Git directory.

It contains the repository's version-control data,
including commit history, references, and configuration.

It is created automatically when a repository is
initialized or cloned.

Developers should not manually edit or delete it
during normal project development.

### practice/

Contains practical exercises and learning materials
created during the SIWES training process.

It is organized by week and day.

Example:

practice/
|
|-- Week 1/
|   |-- Day 1/
|   |-- Day 2/
|   |-- Day 3/
|   |-- Day 4/
|   |-- Day 5/

### docs/

Contains project documentation.

Examples include:

- Development environment documentation.
- Repository structure documentation.
- Installation instructions.
- Technical documentation.
- System design documentation.

### .gitignore

Contains patterns specifying which untracked files
Git should ignore.

### LICENSE

Contains the legal terms governing the use and
distribution of the project.

### README.md

Introduces the project and provides important
information to developers and other readers.

## 4. Future Application Structure

As implementation progresses, the repository may
eventually include directories such as:

app/
public/
database/
tests/

Their final organization will depend on the actual
application architecture and implementation requirements.

These directories are planned, not yet implemented.

## 5. Organizational Principles

The project will follow these principles:

1. Keep related files together.
2. Use descriptive directory names.
3. Separate application code from documentation.
4. Separate database resources from application logic.
5. Keep practical training materials organized.
6. Avoid unnecessary duplication.
7. Exclude local secrets and generated files.
8. Update documentation when the structure changes.

## 6. Conclusion

A well-organized repository makes the project easier
to understand, maintain, test, and extend.

This document will be updated as the SIWES_SPMS
application structure develops.
```

Notice that we are documenting the current structure separately from the future application structure. This prevents documentation from claiming that directories or features already exist when they have not yet been implemented.

## 7. Inspect the Updated Repository

After creating the files, your repository should resemble:

```text
SIWES_SPMS/
│
├── .git/
│
├── practice/
│   └── Week 1/
│       ├── Day 1/
│       ├── Day 2/
│       ├── Day 3/
│       ├── Day 4/
│       └── Day 5/
│
├── docs/
│   ├── DEVELOPMENT-ENVIRONMENT.md
│   └── REPOSITORY-STRUCTURE.md
│
├── .gitignore
├── LICENSE
└── README.md
```

Your actual Day 1–5 folder names may be more descriptive than the shortened names shown above.

Check the repository:

```powershell
Get-ChildItem -Force
```

Inspect the documentation directory:

```powershell
Get-ChildItem .\docs
```

Check Git:

```bash
git status
```

## 8. Practise Git Ignore Verification

We will now verify that Git recognizes the ignore rules.

First, create a temporary file:

```powershell
New-Item -ItemType File -Name "test.log"
```

Check whether Git ignores it:

```bash
git check-ignore -v test.log
```

You should see the matching rule from `.gitignore`.

Now check:

```bash
git status
```

The `test.log` file should not appear among ordinary untracked files.

Remove the temporary file:

```powershell
Remove-Item test.log
```

### Additional Exercise

Try the following command:

```bash
git status --ignored
```

Observe how Git displays ignored files.

This helps distinguish between files that Git is tracking, files it has not tracked, and files excluded by ignore rules.

## 9. Review Changes Before Committing

Before committing, inspect the files.

Run:

```bash
git status
```

Review the staged changes after staging:

```bash
git diff --cached
```

If you have not staged anything yet, this command may produce no output.

Stage the intended files:

```bash
git add .gitignore docs/
```

Inspect the staged changes:

```bash
git status
```

Then:

```bash
git diff --cached
```

Confirm that:

- `.gitignore` is included.
- `docs/DEVELOPMENT-ENVIRONMENT.md` is included.
- `docs/REPOSITORY-STRUCTURE.md` is included.
- No credentials or private files are included.

## 10. Commit the Changes

Once everything is correct, create a commit:

```bash
git commit -m "Add repository management documentation"
```

Inspect the latest commit:

```bash
git show --stat
```

Check repository status:

```bash
git status
```

## 11. Push to GitHub

Push the changes using:

```bash
git push origin main
```

Use the appropriate branch name if your working branch is different.

Open the remote repository on GitHub.

Verify that:

- `.gitignore` is visible.
- The docs directory exists.
- Both documentation files are present.
- The latest commit is visible.

Remember that the .git directory itself is not uploaded as an ordinary project directory. GitHub hosts the repository's version-control information separately.

## 12. Final Assessment Questions

Answer these questions in your own words:

1. What is repository management?
2. Why do we create a docs directory?
3. Why is .gitignore important?
4. What happens when a file matches an ignore rule?
5. Why should .env be excluded from Git?
6. Why is .env.example useful?
7. What is the difference between source code and generated files?
8. What is the responsibility of the development environment?
9. Why should developers document installed software versions?
10. What is the difference between current and planned repository structure?
11. Why should developers inspect staged files before committing?
12. Why should the .git directory not be manually modified?

## 13. Practical Completion Checklist

- [ ] Inspected the existing SIWES_SPMS repository.
- [ ] Verified the current Git branch and remote.
- [ ] Created the root .gitignore file.
- [ ] Added appropriate ignore patterns.
- [ ] Created the docs directory.
- [ ] Created DEVELOPMENT-ENVIRONMENT.md.
- [ ] Created REPOSITORY-STRUCTURE.md.
- [ ] Verified an ignored temporary file.
- [ ] Reviewed staged changes.
- [ ] Committed the changes.
- [ ] Pushed the changes to GitHub.
- [ ] Verified the updated remote repository.

## 14. Week One Completion

Congratulations!

You have completed the five days of Week One practical training.

During this week, you have worked through:

1. Open-source development and repository exploration.
2. Git fundamentals and command-line practice.
3. Git workflow, branches, and merging.
4. GitHub remote repositories and collaborative workflow.
5. Repository management and development environment.

These topics establish the foundation for working on a collaborative software development project.

The next stage will build upon this foundation as we begin preparing for actual application development.

**End of Day 5 Practical.**

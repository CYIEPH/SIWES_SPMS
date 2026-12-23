
# Day 5: Repository Management and Development Environment

## 1. Introduction

Throughout this week, we have learned how to use Git, manage commits, create branches, connect local repositories to GitHub, and collaborate with other developers.

However, creating a repository and pushing files to GitHub is not enough to maintain a professional software project.

A software repository must be properly organized, documented, maintained, and protected.

Developers must understand which files belong in a repository, which files should remain local, how to organize project directories, and how to prepare the development environment.

This lesson introduces the practices that help developers maintain clean, secure, and manageable software repositories.

## 2. Learning Objectives

By the end of this lesson, you should be able to:

1. Explain repository management.
2. Understand the importance of project directory structures.
3. Identify common files and directories in software projects.
4. Explain the purpose of README.md.
5. Understand the purpose of .gitignore.
6. Identify files that should not be committed to Git.
7. Understand sensitive configuration files and environment variables.
8. Explain the difference between source code, dependencies, configuration, and generated files.
9. Understand development environments.
10. Maintain a clean and organized Git repository.

## 3. What Is Repository Management?

Repository management is the process of organizing, maintaining, documenting, protecting, and controlling the contents of a software repository.

It involves more than simply tracking changes with Git.

Good repository management ensures that:

- Project files are logically organized.
- Developers can easily understand the project.
- Important documentation is available.
- Sensitive information is protected.
- Unnecessary files are excluded.
- Changes are properly tracked.
- Other developers can understand how to set up and work with the project.

A poorly managed repository can make software development confusing, especially when multiple developers are involved.

## 4. Understanding Project Directory Structures

A project directory structure describes how files and folders are arranged within a software project.

A well-organized structure makes a project easier to understand, maintain, test, and extend.

Consider this example:

```text
student-profile-system/
│
├── app/
│   ├── controllers/
│   ├── models/
│   └── views/
│
├── public/
│   ├── css/
│   ├── js/
│   └── images/
│
├── database/
│   ├── migrations/
│   └── seeds/
│
├── docs/
│
├── tests/
│
├── vendor/
│
├── .gitignore
├── .env
├── .env.example
├── composer.json
├── composer.lock
├── LICENSE
└── README.md
```

This is an illustrative PHP application structure. Not every project needs all these directories or files.

### Understanding the Directories

#### app/

Contains the main application logic.

It may contain:

- Controllers: handle incoming requests and coordinate application operations.
- Models: represent and manage application data and business logic.
- Views: contain the presentation layer displayed to users.

#### public/

Contains publicly accessible application resources.

Examples:

- CSS files.
- JavaScript files.
- Images.
- Public entry point such as index.php.

#### database/

Contains database-related files.

Examples:

- SQL scripts.
- Database migrations.
- Database seed data.

#### docs/

Contains project documentation.

Examples:

- Installation instructions.
- System requirements.
- Architecture documentation.
- Development guidelines.

#### tests/

Contains automated tests used to verify application behavior.

#### vendor/

Usually contains third-party PHP packages installed through Composer.

It is normally generated from dependency definitions rather than manually maintained.

## 5. Important Repository Files

A software repository commonly contains several important files.

### README.md

The README file is usually the first document a developer encounters when opening a repository.

It introduces the project and explains how to use or contribute to it.

A good README may contain:

1. Project title.
2. Project description.
3. Project objectives.
4. Features.
5. Technologies used.
6. Installation instructions.
7. Usage instructions.
8. Project structure.
9. Contribution guidelines.
10. License information.

Example:

```markdown
# Student Profile Management System

A web-based application designed to manage student profile information.

## Technologies

- HTML
- CSS
- JavaScript
- PHP
- MySQL

## Features

- Student registration.
- Student login.
- Profile management.
- Administrative management.

## Installation

1. Install XAMPP.
2. Clone the repository.
3. Place the project inside htdocs.
4. Start Apache and MySQL.
5. Configure the database.
6. Open the project through localhost.

## License

See the LICENSE file.
```

The example is illustrative. Actual installation instructions should reflect the application's implementation.

### LICENSE

The LICENSE file specifies the legal terms under which other people may use, modify, distribute, or contribute to the project.

Common open-source licenses include:

- MIT License.
- Apache License 2.0.
- GNU General Public License (GPL).

A license should not be selected carelessly because different licenses impose different conditions.

### .gitignore

The `.gitignore` file tells Git which untracked files and directories it should intentionally ignore.

It is particularly useful for excluding:

- Temporary files.
- Generated files.
- Local configuration files.
- Sensitive credentials.
- Dependency directories when appropriate.
- Operating-system-generated files.
- Editor-specific temporary files.

Example:

```gitignore
# Ignore environment files containing local configuration.
.env

# Ignore dependencies installed by Composer.
vendor/

# Ignore Node.js dependencies.
node_modules/

# Ignore temporary log files.
*.log

# Ignore Windows-generated metadata.
Thumbs.db
Desktop.ini

# Ignore VS Code temporary workspace files.
.vscode/*.log
```

Important:

Git does not automatically remove files that have already been committed simply because they are added to `.gitignore`.

Also, `.gitignore` primarily prevents untracked files from being added accidentally. It is not a security mechanism for files already tracked by Git.

### .env

An `.env` file commonly stores environment-specific configuration.

Examples include:

- Database host.
- Database name.
- Database username.
- Database password.
- Application environment.

Example:

```env
APP_ENV=development
DB_HOST=localhost
DB_NAME=student_profile_system
DB_USER=root
DB_PASSWORD=
```

Actual values depend on the local development environment.

Sensitive `.env` files should generally not be committed to a public repository.

### .env.example

This file provides a template showing which environment variables are required without exposing actual private credentials.

Example:

```env
APP_ENV=development
DB_HOST=localhost
DB_NAME=your_database_name
DB_USER=your_database_user
DB_PASSWORD=your_database_password
```

The example file can be committed because it contains placeholders rather than actual secrets.

### composer.json

Used by PHP Composer to describe project dependencies and configuration.

It can contain:

- Package requirements.
- Development dependencies.
- Autoloading configuration.
- Project metadata.
- Scripts.

### composer.lock

Records the exact versions of dependencies resolved for a Composer project.

For an application, this file is normally committed so developers can install consistent dependency versions.

## 6. Understanding .gitignore in Greater Detail

The `.gitignore` file uses patterns to specify which untracked files Git should ignore.

Examples:

| Pattern | Meaning |
|---|---|
| `*.log` | Ignore files ending in .log. |
| `*.tmp` | Ignore temporary files ending in .tmp. |
| `.env` | Ignore a file named .env. |
| `vendor/` | Ignore the vendor directory. |
| `node_modules/` | Ignore the node_modules directory. |
| `*.zip` | Ignore ZIP files. |
| `temp/` | Ignore a directory named temp. |

### Important Commands

Check repository status:

```bash
git status
```

Check whether Git ignores a particular file:

```bash
git check-ignore -v .env
```

Display ignored files:

```bash
git status --ignored
```

Remove a previously tracked file from Git's index while keeping the local file:

```bash
git rm --cached filename
```

For an already tracked directory:

```bash
git rm -r --cached directory-name
```

Then commit the change.

Remember: removing a sensitive file from the latest commit does not erase it from previous commits. Exposed credentials should be rotated immediately, and repository history may need additional cleanup.

## 7. Understanding Source Files, Dependencies, and Generated Files

Software projects contain different categories of files.

### Source Files

These are files written or maintained by developers to implement the application.

Examples:

- PHP files.
- HTML files.
- CSS files.
- JavaScript files.
- Python files.
- C++ files.

These are generally important parts of the repository.

### Dependencies

Dependencies are external libraries or packages that a project needs to function.

Examples:

- PHP Composer packages.
- JavaScript npm packages.
- Python packages.

Dependency directories are often generated through package managers.

However, dependency definitions and lock files are usually important repository contents.

### Generated Files

Generated files are created automatically during development, execution, testing, or building.

Examples:

- Cache files.
- Temporary logs.
- Compiled output.
- Test reports.
- Build artifacts.

Whether they should be committed depends on the project and its deployment requirements.

### Configuration Files

Configuration files define how software behaves in a particular environment.

Examples:

- Database connection settings.
- Application configuration.
- Build configuration.
- Package-manager configuration.

Configuration files may contain public settings or sensitive values. These must be treated differently.

## 8. Understanding Development Environments

A development environment is the collection of software, tools, configurations, and resources used to develop and test an application.

For our PHP-based SIWES project, the development environment includes:

- Windows operating system.
- XAMPP.
- Apache web server.
- MySQL database server.
- PHP interpreter.
- Visual Studio Code.
- Git.
- GitHub.
- A web browser.

Each component has a specific responsibility.

### Windows

Provides the operating system and environment where the development tools run.

### XAMPP

Provides a local development stack.

It commonly includes:

- Apache.
- MariaDB (used in many XAMPP installations as the MySQL-compatible database server).
- PHP.
- phpMyAdmin.

### Apache

Receives HTTP requests and serves web pages or executes PHP applications through the configured PHP integration.

### PHP

Processes server-side application code.

### MySQL / MariaDB

Stores and manages application data.

### Visual Studio Code

Provides the code-editing environment.

### Git

Tracks project changes and manages version history.

### GitHub

Hosts the remote repository and provides collaboration tools.

## 9. Development Environment vs Production Environment

These environments serve different purposes.

### Development Environment

Used while writing, modifying, and testing software.

Characteristics:

- Developers can modify source code.
- Debugging tools may be enabled.
- Test data may be used.
- Configuration is usually local.
- Errors can be displayed for debugging, where appropriate.

### Production Environment

Used to run the application for actual users.

Characteristics:

- Application code is deployed.
- Sensitive credentials must be protected.
- Debugging output should not expose internal information.
- Security controls are important.
- Backups and monitoring are necessary.

A developer should not assume that a configuration suitable for local development is automatically safe for production.

## 10. Repository Security and Sensitive Information

A repository can expose sensitive information if developers are careless.

Examples include:

- Database passwords.
- API keys.
- Personal access tokens.
- SSH private keys.
- Private certificates.
- Production credentials.

Never commit actual secrets to a public repository.

### Good Security Practices

1. Keep sensitive local configuration outside version control.
2. Use `.gitignore` for files that must not be committed.
3. Provide `.env.example` templates where appropriate.
4. Use different credentials for development and production.
5. Never share passwords or private tokens in source code.
6. Review staged changes before committing.
7. Rotate credentials immediately if they are exposed.

Useful command:

```bash
git diff --cached
```

This allows you to inspect staged changes before committing.

## 11. Repository Maintenance

Repository maintenance involves regularly reviewing and improving the state of a repository.

Common activities include:

- Removing unnecessary files.
- Updating documentation.
- Reviewing repository structure.
- Updating dependencies carefully.
- Reviewing open issues and pull requests.
- Checking branch status.
- Keeping local branches synchronized.
- Ensuring secrets are not committed.
- Reviewing `.gitignore`.
- Maintaining a useful commit history.

### Useful Git Commands

Inspect repository status:

```bash
git status
```

View commit history:

```bash
git log --oneline --graph --all
```

Inspect remote connections:

```bash
git remote -v
```

List local branches:

```bash
git branch
```

List local and remote-tracking branches:

```bash
git branch -a
```

Review staged changes:

```bash
git diff --cached
```

Check the latest commit:

```bash
git show --stat
```

## 12. Documentation and Team Collaboration

Documentation helps developers understand how a project works and how to contribute.

A collaborative software project may contain:

- README.md: General project information.
- CONTRIBUTING.md: Contribution instructions.
- LICENSE: Legal usage conditions.
- CHANGELOG.md: Record of important project changes.
- docs/: Detailed project documentation.
- .gitignore: Files excluded from version control.

Not every project needs every document.

For example, a small project may need only a README and LICENSE, while a larger collaborative project may require extensive documentation.

### CONTRIBUTING.md

Explains how developers should contribute to a project.

It may include:

- How to clone the repository.
- How to create feature branches.
- Commit message conventions.
- Pull request procedures.
- Coding standards.
- Testing requirements.

### CHANGELOG.md

Records notable changes made to the project over time.

Example:

```markdown
# Changelog

## [Unreleased]

### Added
- Initial project documentation.

## [1.0.0]

### Added
- Initial project structure.
```

A changelog should record meaningful changes rather than every minor edit.

## 13. Repository Management Best Practices

1. Maintain a logical directory structure.
2. Keep documentation updated.
3. Use meaningful filenames.
4. Avoid committing unnecessary generated files.
5. Protect passwords and other secrets.
6. Maintain a useful `.gitignore`.
7. Use descriptive commit messages.
8. Use branches for separate development tasks.
9. Review changes before committing.
10. Keep dependencies and their definitions organized.
11. Document the development environment.
12. Keep the repository understandable to new contributors.

## 14. Knowledge Check

Answer these questions in your own words:

1. What is repository management?
2. Why is project directory organization important?
3. What is the purpose of README.md?
4. What is the purpose of LICENSE?
5. Explain how .gitignore works.
6. Does .gitignore automatically remove previously committed files?
7. What is the difference between .env and .env.example?
8. What are dependencies?
9. What are generated files?
10. What is a development environment?
11. What is the difference between a development environment and a production environment?
12. Why should database passwords not be committed to GitHub?
13. What is the purpose of CONTRIBUTING.md?
14. What information can a CHANGELOG.md contain?
15. Why should developers inspect staged changes before committing?

## 15. Day 5 Learning Outcomes

After completing this lesson and the practical exercise, you should be able to:

- Organize a software repository.
- Identify important repository files.
- Create and maintain a .gitignore file.
- Distinguish source files from generated files and dependencies.
- Protect sensitive configuration.
- Document a development environment.
- Maintain a clean and understandable project repository.
- Prepare a repository for collaborative software development.

**End of Day 5 Lesson.**

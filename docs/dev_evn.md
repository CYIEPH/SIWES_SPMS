
# Development Environment

## 1. Introduction

This document describes the development environment used for the Student Profile Management System (SIWES_SPMS).

It identifies the operating system, development tools, software, and services required for developing and testing the project.

The purpose is to help every contributor understand the tools used in the project and prepare an appropriate local development environment.

## 2. Operating System

The current development environment uses:

- Operating System: Microsoft Windows
- Local Development Stack: XAMPP
- Project Directory: C:\xampp\htdocs\SIWES_SPMS

## 3. Development Tools

### 3.1 Visual Studio Code

Visual Studio Code is the primary source-code editor used for this project.

It provides facilities for:

- Creating and editing source-code files.
- Managing project directories and files.
- Using an integrated terminal.
- Working with Git.
- Installing programming and development extensions.
- Debugging and maintaining application code.

### 3.2 Git

Git is the distributed version control system used to manage changes within the project.

It supports:

- Tracking file modifications.
- Recording project history through commits.
- Creating and managing branches.
- Merging changes.
- Collaborating with other developers.
- Maintaining different versions of the project.

### 3.3 GitHub

GitHub is the online platform used to host the remote project repository.

It provides facilities for:

- Hosting project source code.
- Managing remote repositories.
- Collaborating with contributors.
- Reviewing proposed changes.
- Managing issues and pull requests.
- Tracking project development activities.

## 4. Local Development Environment

XAMPP is used to provide the local server environment for the intended PHP application.

The project is located inside the XAMPP document root:

C:\xampp\htdocs\SIWES_SPMS

The main components include:

### 4.1 Apache

Apache is the web server responsible for receiving HTTP requests and serving web resources.

It allows the locally developed application to be accessed through a web browser.

### 4.2 PHP

PHP is the server-side programming language intended for implementing the application's backend functionality.

It will handle application operations such as processing requests, managing sessions, and communicating with the database.

### 4.3 MySQL-Compatible Database Server

The database service provided by the installed XAMPP distribution will be used for storing and managing application data.

The project is intended to use a relational database for student records and other application information.

The exact database server version should be verified in the local environment.

### 4.4 phpMyAdmin

phpMyAdmin is a browser-based database management tool supplied with XAMPP.

It can be used to:

- Create databases.
- Create database tables.
- Execute SQL statements.
- Inspect database records.
- Manage database operations.

## 5. Web Browser

A modern web browser is required to access and test the application.

The local application will be accessed through an address similar to:

http://localhost/SIWES_SPMS/

This address will be used when the application implementation is ready.

## 6. Intended Development Technologies

The project is intended to use the following technologies:

### HTML

Used to define the structure and content of web pages.

### CSS

Used to control the presentation, layout, and appearance of web pages.

### JavaScript

Used to implement client-side interactivity and browser-based functionality.

### PHP

Used to implement server-side application functionality.

### MySQL

Used as the relational database technology for storing and retrieving application data.

## 7. Environment Preparation

A contributor preparing to work on the project should:

1. Install a compatible version of XAMPP.
2. Install Git.
3. Install Visual Studio Code.
4. Install a modern web browser.
5. Clone the project repository.
6. Place the project in the appropriate XAMPP htdocs directory.
7. Open the project folder in Visual Studio Code.
8. Start Apache and the database service when required.
9. Verify that the local development environment works.

## 8. Software Version Information

Installed software versions should be documented after verification.

The following commands can help identify installed versions:

Git:

git --version

PHP:

php --version

Composer:

composer --version

Node.js:

node --version

npm:

npm --version

Not every tool listed above is necessarily required at the current stage of development.

Only record versions of tools that are actually installed and verified.

## 9. Security Considerations

All contributors should observe the following security practices:

- Never commit database passwords or other sensitive credentials.
- Avoid placing private access tokens in source-code files.
- Keep local environment configuration out of version control.
- Use appropriate development and production credentials.
- Review files before staging and committing changes.
- Never publish private keys or authentication secrets.
- Follow the project's repository security guidelines.

## 10. Conclusion

This document establishes the general development environment for SIWES_SPMS.

It provides contributors with an overview of the operating system, development tools, server environment, and technologies intended for the project.

It should be updated whenever the project's development requirements or environment change.

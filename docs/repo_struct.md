
# Repository Structure

## 1. Introduction

This document describes the organization of the SIWES_SPMS repository.

It explains the purpose of the existing project directories and files and establishes the organizational principles that will guide future development.

A properly organized repository makes a software project easier to understand, maintain, extend, and collaborate on.

## 2. Current Repository Structure

The current repository is organized as follows:

SIWES_SPMS/
|
|-- .git/
|
|-- practice/
|   |
|   |-- Week 1/
|       |
|       |-- Day 1 - Open-source Development/
|       |-- Day 2 - Git Fundamentals/
|       |-- Day 3 - Git Workflow and Branches/
|       |-- Day 4 - GitHub Remote Repositories/
|       |-- Day 5 - Repository Management/
|
|-- docs/
|   |
|   |-- DEVELOPMENT-ENVIRONMENT.md
|   |-- REPOSITORY-STRUCTURE.md
|
|-- .gitignore
|-- LICENSE
|-- README.md

Note: The .gitignore file is planned for creation during the repository management practical exercise.

## 3. Directory Descriptions

### 3.1 .git/

The .git directory contains the internal data required by Git to manage the repository.

It stores information such as:

- Commit history.
- Branch references.
- Repository configuration.
- Version-control metadata.

It is automatically created when a repository is initialized or cloned.

Developers should not manually modify or delete this directory during normal project development.

### 3.2 practice/

The practice directory contains practical exercises and learning materials developed during the SIWES training period.

It organizes training activities by week and day.

Example:

practice/
|
|-- Week 1/
|   |-- Day 1/
|   |-- Day 2/
|   |-- Day 3/
|   |-- Day 4/
|   |-- Day 5/

Future training materials will be organized using the same approach.

### 3.3 docs/

The docs directory contains documentation relating to the project.

It provides information that helps contributors understand the project, its environment, and its organization.

Current documentation files include:

- DEVELOPMENT-ENVIRONMENT.md
- REPOSITORY-STRUCTURE.md

Additional documentation may be introduced as the project develops.

### 3.4 .gitignore

The .gitignore file specifies patterns for untracked files and directories that Git should ignore.

It helps prevent unnecessary local files, temporary files, generated content, and sensitive configuration files from being added accidentally.

This file will be created and configured during the repository management practical exercise.

### 3.5 LICENSE

The LICENSE file specifies the legal terms governing the use, modification, and distribution of the project.

Contributors should refer to this file when determining the applicable licensing conditions.

### 3.6 README.md

The README.md file introduces the project.

It provides general information to developers and other people visiting the repository.

It may contain:

- Project title and description.
- Project objectives.
- Features.
- Technologies used.
- Installation instructions.
- Usage instructions.
- Contribution information.

## 4. Planned Application Structure

As application implementation progresses, additional directories will be introduced.

Possible directories include:

app/
public/
database/
tests/

Their exact organization will depend on the final application architecture and implementation requirements.

These directories are planned components and should not be considered existing project directories until they are actually created.

## 5. Repository Organization Principles

The project will follow these organizational principles:

1. Keep related files and resources together.
2. Use clear and descriptive directory names.
3. Separate application code from project documentation.
4. Organize database resources appropriately.
5. Maintain practical training materials separately from application code.
6. Avoid unnecessary file duplication.
7. Exclude local secrets and unnecessary generated files from version control.
8. Maintain meaningful documentation.
9. Keep the repository understandable to new contributors.
10. Update this document whenever significant structural changes occur.

## 6. Future Documentation

As the project develops, the docs directory may contain additional documents, including:

- Installation and setup instructions.
- System requirements.
- System architecture documentation.
- Database design documentation.
- User documentation.
- Developer guidelines.
- Testing documentation.

Only create these documents when the corresponding project requirements and implementation details are established.

## 7. Conclusion

The SIWES_SPMS repository is organized to support collaborative development and practical learning.

Its structure separates training materials, project documentation, and application resources.

This document will be maintained as the project grows and new directories and files are introduced.

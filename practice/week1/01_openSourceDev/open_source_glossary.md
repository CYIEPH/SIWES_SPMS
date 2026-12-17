
# Day 1: Open-source Development — Concepts and Glossary

## 1. Introduction

Open-source development is a software development approach in which the source code of a program is made available under a licence that permits people to use, inspect, modify and redistribute it according to the licence terms.

It encourages collaboration, transparency, learning and improvement. Developers can study existing projects, identify problems, suggest improvements and contribute code or documentation.

Examples of well-known open-source software include:

- Linux — an open-source operating system kernel.
- Mozilla Firefox — a web browser.
- VLC Media Player — a multimedia player.
- LibreOffice — an office productivity suite.
- WordPress — a content management system.
- Git — a distributed version control system.

**Important:** Open-source does not simply mean that software is free of charge. It concerns the freedoms granted by the software's licence. Some open-source software may be sold commercially.

## 2. Source Code and Software

### 2.1 What is source code?

Source code is the human-readable set of instructions written by a programmer using a programming language.

For example:

```php
<?php
echo "Hello, World!";
?>
```

This is a small PHP program. Because its instructions can be read and modified by a programmer, it is source code.

A computer may execute source code directly through an interpreter or process it through a compiler, depending on the programming language and execution environment.

### 2.2 What is software?

Software is a collection of programs, instructions and related data that enables a computer or other device to perform specific tasks.

Examples include operating systems, web browsers, database systems, mobile applications and desktop applications.

## 3. Open-source and Proprietary Software

### 3.1 Open-source software

Open-source software makes its source code available under a licence that grants users specified rights to use, study, modify and redistribute the software.

Examples:
- Linux
- Firefox
- VLC Media Player
- LibreOffice

### 3.2 Proprietary software

Proprietary software is controlled by an individual, company or organization that retains rights over its source code and distribution. Users generally receive permission to use the software under specified terms, but they may not have permission to inspect, modify or redistribute its source code.

Examples:
- Microsoft Windows
- Microsoft Office
- Adobe Photoshop

### 3.3 Comparison

| Feature | Open-source software | Proprietary software |
|---|---|---|
| Source code | Available under the licence terms | Generally not publicly available |
| Modification | Permitted under licence terms | Usually restricted |
| Redistribution | Permitted under licence terms | Usually restricted |
| Development | May involve public collaboration | Usually controlled by the owner |
| Cost | May be free or commercial | May be free, paid or subscription-based |
| Support | Community, commercial or both | Often provided by the vendor |
| Control | Distributed among permitted contributors and maintainers | Primarily controlled by the owner |

Neither category is automatically more secure or better. Software quality, security and suitability depend on how it is designed, developed, maintained and used.

## 4. Benefits and Challenges of Open-source Development

### 4.1 Benefits

1. **Transparency:** Users and developers can inspect the source code.
2. **Collaboration:** Developers from different locations can contribute.
3. **Learning:** Beginners can study real-world software projects.
4. **Customization:** Users can modify software within the licence terms.
5. **Community improvement:** Bugs and weaknesses can be reported and addressed.
6. **Reduced vendor dependence:** Users may have more freedom to maintain or adapt the software.

### 4.2 Challenges

1. **Maintenance:** Some projects may have few active maintainers.
2. **Documentation:** Instructions may be incomplete or outdated.
3. **Security risks:** Public source code does not guarantee that software is secure.
4. **Compatibility:** Software may not work with every device or environment.
5. **Learning difficulty:** Large projects may contain complex code and architecture.
6. **Uncertain support:** Community support may not provide guaranteed response times.

## 5. Software Licences

A software licence is a legal instrument that defines how software may be used, modified, copied and distributed.

Open-source projects use licences to communicate the permissions and obligations that apply to their code.

### 5.1 MIT Licence

The MIT Licence is a permissive open-source licence.

In general, it allows users to use, copy, modify, merge, publish, distribute, sublicense and sell copies of the software, provided that the required copyright and licence notices are retained.

It is commonly selected for projects where developers want to permit broad reuse.

### 5.2 Apache Licence 2.0

The Apache Licence 2.0 is another permissive open-source licence.

It allows use, modification and distribution subject to its conditions. It also contains express patent-licensing provisions and requirements concerning notices and modifications.

It is useful to understand that Apache-2.0 has more detailed terms than the MIT Licence.

### 5.3 GNU General Public Licence (GPL)

The GNU GPL is a copyleft open-source licence.

It permits users to use, study, modify and distribute the software. However, when distributing covered modified or combined works, the licence imposes conditions that generally require the corresponding source code to be made available under the GPL's terms.

The GPL is designed to preserve users' freedoms in redistributed versions.

### 5.4 Introductory comparison

| Licence | General category | Key idea |
|---|---|---|
| MIT | Permissive | Broad reuse with required notices |
| Apache-2.0 | Permissive | Broad reuse, with additional terms including patent provisions |
| GPL | Copyleft | Redistribution of covered derivative works must comply with GPL requirements |

**Licence reminder:** This is an introductory explanation, not legal advice. Always read the actual licence before reusing or distributing software.

## 6. Understanding Open-source Project Roles

### 6.1 Project owner

The project owner is the person or organization that owns or controls the repository on a hosting platform.

The owner may manage permissions, settings and project administration.

### 6.2 Maintainer

A maintainer is a person responsible for overseeing a project's development and quality.

Typical responsibilities include:
- Reviewing proposed changes.
- Managing issues and bug reports.
- Approving or rejecting contributions.
- Maintaining documentation.
- Coordinating releases.
- Ensuring that changes follow project standards.

### 6.3 Contributor

A contributor is anyone who makes a useful contribution to a project.

Contributions may include:
- Writing or improving source code.
- Fixing bugs.
- Improving documentation.
- Reporting bugs.
- Testing software.
- Translating project content.
- Suggesting improvements.

A contributor does not necessarily have permission to merge changes directly into the main branch.

### 6.4 User

A user is someone who uses the software. A user may never contribute to its development.

Users can still help projects by reporting bugs, describing problems and sharing feedback.

## 7. Important Repository Terms

| Term | Meaning |
|---|---|
| Repository (repo) | A storage location for project files and, when managed by Git, their version history. |
| README | A document that introduces a project and explains how to use or contribute to it. |
| Source code | The human-readable instructions used to build or run software. |
| Commit | A recorded snapshot of changes in a Git repository. |
| Branch | An independent line of development within a repository. |
| Issue | A record used to discuss a bug, question, task or proposed improvement. |
| Pull request | A proposal to review and integrate changes into another branch or repository. |
| Release | A published version of a project, often associated with a tag and release notes. |
| Fork | A separate copy of a repository under another account or organization. |
| Clone | A local copy of a remote Git repository, including its Git history. |
| Maintainer | A person who helps manage and maintain a project. |
| Contributor | A person who contributes to a project. |
| Licence | The legal terms governing the use and distribution of software. |
| Commit history | The chronological record of commits in a repository. |
| Default branch | The branch GitHub uses as the repository's primary branch, commonly named `main` or usually changed to `master`. |

## 8. Why Developers Study Open-source Projects

Studying open-source projects helps developers understand how real software is organized and maintained.

A beginner can learn:

- How project folders are structured.
- How developers write documentation.
- How changes are recorded.
- How bugs are reported and discussed.
- How contributors collaborate.
- How software licences affect reuse.
- How projects publish versions and releases.

For our Student Profile Management System, GitHub provides a place to store our project, document our progress and collaborate with other trainees.

## 9. Practical Activities

Complete these activities after studying the material.

### Activity 1: Software classification

Classify the following as open-source or proprietary software. Verify your answers by checking the software's official licence or documentation.

1. Linux
2. Microsoft Windows
3. Mozilla Firefox
4. Adobe Photoshop
5. VLC Media Player
6. LibreOffice

### Activity 2: Licence investigation

Find the licence used by each of these projects:

1. Git
2. Mozilla Firefox
3. WordPress

Record the licence name and one important permission or obligation associated with it.

### Activity 3: Terminology

Explain the difference between:

1. A contributor and a maintainer.
2. A repository and a branch.
3. A commit and a release.
4. A fork and a clone.
5. Open-source and free-of-charge software.

### Activity 4: Reflection

Explain at least three ways open-source development can help a Computer Science student become a better software developer.

## 10. Knowledge Check

1. What is source code?
2. What makes software open-source?
3. Does open-source always mean free of charge?
4. State four differences between open-source and proprietary software.
5. What is the purpose of a software licence?
6. What is the main idea behind the GPL?
7. Mention three responsibilities of a project maintainer.
8. Can a person contribute to a project without writing code? Explain.
9. What is a README file?
10. Why is open-source development useful for learning software engineering?

## 11. Expected Learning Outcome

By the end of this session, a trainee should be able to:

- Explain open-source development.
- Distinguish open-source from proprietary software.
- Explain the purpose of software licences.
- Identify common repository terms.
- Distinguish project owners, maintainers, contributors and users.
- Explain why developers study and contribute to open-source projects.

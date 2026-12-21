
# Day 1: Practical — Exploring GitHub Repositories

## 1. Introduction

GitHub is an online platform for hosting and collaborating on software projects. It uses Git, a version control system, to track changes to project files.

Developers use GitHub to:
- Host and share repositories.
- Collaborate with other developers.
- Review proposed changes.
- Report and track bugs.
- Manage project tasks.
- Publish releases and documentation.

A GitHub repository is more than a folder containing source code. It can also contain project documentation, version history, contribution guidelines, licences, issue discussions and release information.

## 2. Objectives

By completing this practical, a trainee should be able to:

1. Open and navigate a GitHub repository.
2. Identify important repository sections.
3. Read and interpret a README file.
4. Explore source-code folders and files.
5. Inspect commits and commit messages.
6. Identify issues, pull requests and releases.
7. Understand contributors and maintainers.
8. Identify a repository's software licence.

## 3. Requirements

- A computer with internet access.
- A web browser.
- A GitHub account is useful but not compulsory for viewing public repositories.

## 4. Practical Task: Explore a Public Repository

For this activity, use the official Git repository:

https://github.com/git/git

This is the source repository for Git itself.

### Step 1: Open the repository

1. Open your browser.
2. Visit https://github.com/git/git
3. Observe the repository's main page.
4. Identify the repository owner and repository name.

The repository address follows this general pattern:

`https://github.com/OWNER/REPOSITORY`

For this example:
- Owner: `git`
- Repository: `git`

### Step 2: Examine the repository overview

Look for the following:

- Repository name.
- Description.
- Visibility (public or private).
- Main or default branch.
- Number of stars.
- Number of forks.
- Repository folders and files.

**Stars** allow GitHub users to bookmark repositories and indicate interest. A star count is not proof that software is secure or high quality.

**Forks** are copies of a repository created under another account or organization. They are commonly used when people want to develop changes independently.

### Step 3: Examine the README

Open the README file if it is displayed on the repository's main page.

A README commonly explains:

- What the project does.
- Why the project exists.
- How to install or use it.
- Requirements and dependencies.
- Where to find documentation.
- How to contribute.
- Where to report problems.

Not every README contains all these sections.

**Practical observation:** Notice how headings, paragraphs, links, lists and code examples make the document easier to read.

### Step 4: Explore the source-code structure

Look through the repository's folders and files.

Do not assume that every repository uses the same folder structure. Each project organizes its code according to its needs, language and architecture.

For each folder or important file you inspect, ask:

1. What might its name suggest?
2. Does the README or another document explain its purpose?
3. Is it source code, documentation, configuration or a project resource?
4. How does it appear to relate to the rest of the project?

Do not modify or download anything for this activity. The objective is to understand how an established project is organized.

### Step 5: Inspect commit history

Click the commit-history link or open the repository's commits page.

A commit is a recorded set of changes in Git.

A commit entry commonly displays:
- A commit message.
- The author.
- The date.
- A commit identifier (hash).

A commit message should briefly explain the purpose of the change.

Examples of useful commit messages:

- `Add installation instructions`
- `Fix configuration handling`
- `Update documentation`
- `Improve error reporting`

A message such as `changes` or `update` gives little information about what was done.

Open a commit and inspect its changed files if the information is available. GitHub can display the differences between the earlier and updated versions.

### Step 6: Explore Issues

Open the repository's Issues section.

An issue is used to report or discuss matters such as:

- Bugs.
- Feature requests.
- Questions.
- Improvements.
- Documentation problems.
- Development tasks.

Observe how issues may contain descriptions, labels, comments, assignments and references to related work.

Not every issue is a confirmed bug. Some are suggestions or questions.

### Step 7: Explore Pull Requests

Open the Pull requests section.

A pull request (PR) is a proposal to merge changes from one branch or repository into another.

A typical pull-request process involves:

1. A contributor makes changes.
2. The contributor pushes those changes to a branch or fork.
3. The contributor opens a pull request.
4. Maintainers or other developers review the changes.
5. Reviewers may request modifications.
6. The changes may be approved and merged.

A pull request is a review and collaboration mechanism. Opening one does not automatically mean that the changes will be accepted.

### Step 8: Explore Releases

Open the Releases section if the repository has one.

A release is a published version of a project. It may include:

- A version number or tag.
- Release notes.
- New features.
- Bug fixes.
- Important changes.
- Downloadable files.

A repository may not publish releases regularly, and some repositories may not use GitHub Releases at all.

### Step 9: Identify contributors

Find the repository's contributors information, where available.

Contributors are people whose work has been recognized in the repository's development history.

Remember that GitHub contributor attribution depends on commit information and GitHub's contribution rules. The person who authenticates and pushes a commit is not necessarily the person recorded as its author.

## 5. Repository Investigation Checklist

Use the repository you explored to complete the following checklist.

- [ ] I identified the repository owner and name.
- [ ] I read the repository description.
- [ ] I inspected the README.
- [ ] I explored the folders and files.
- [ ] I inspected at least three commits.
- [ ] I opened the Issues section.
- [ ] I explored the Pull requests section.
- [ ] I checked whether releases are available.
- [ ] I identified the licence.
- [ ] I examined the contributors information.

## 6. Second Repository: Explore a Different Project

Choose one additional public open-source project.

Suggested projects:

- https://github.com/WordPress/wordpress-develop
- https://github.com/microsoft/TypeScript
- https://github.com/twbs/bootstrap
- https://github.com/torvalds/linux

Compare its organization and documentation with the Git repository.

You do not need to understand every line of source code. Concentrate on the repository's structure and collaboration features.

## 7. Practical Questions

1. What is the name of the repository you explored?
2. Who owns the repository?
3. What is the purpose of its README?
4. Mention three folders or files you observed and describe what you think they are used for.
5. What information can be obtained from a commit?
6. What is the purpose of an issue?
7. What is the difference between an issue and a pull request?
8. What information can be found in a release?
9. What is the role of a maintainer?
10. Why should a developer inspect a project's licence before reusing its code?

## 8. Discussion and Reflection

Discuss the following with other trainees:

1. Why do large software projects need documentation?
2. How can contributors work together without directly changing the same files?
3. Why should maintainers review proposed changes?
4. What can a beginner learn by studying an established repository?
5. Which repository structure or documentation practice would be useful in our Student Profile Management System?

## 9. Expected Output

At the end of this practical, each trainee should have:

- A basic understanding of GitHub repository navigation.
- Familiarity with README files, source folders and commit history.
- An understanding of issues, pull requests and releases.
- An introductory understanding of contributors and maintainers.
- Notes from exploring at least two public repositories.

## 10. Connection to Our SIWES Project

Our `SIWES_SPMS` repository will use the same general principles:

- A README to explain the project.
- Folders to organize practical exercises and application files.
- Commits to record progress.
- Issues to track tasks and problems.
- Branches to isolate development work when appropriate.
- A licence to communicate reuse permissions.

The purpose of this practical is not to copy another project's structure blindly. It is to learn how developers organize and maintain software projects, then apply suitable practices to our own work.

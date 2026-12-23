
# Day 4: GitHub Remote Repositories and Collaborative Workflow

## 1. Introduction

In the previous lessons, we learned how to use Git to track changes, create commits, work with branches, merge branches, and resolve merge conflicts.

However, so far, most of our activities have taken place on our local computers.

Software development is rarely limited to one computer or one developer. Developers need to share their work, access repositories from different computers, and collaborate with other developers.

This is where remote repositories and platforms such as GitHub become important.

A remote repository is a version of a Git repository hosted somewhere other than your local computer. It allows developers to exchange changes and collaborate on a project.

GitHub is a cloud-based platform that hosts Git repositories and provides tools for collaboration, project management, code review, and software development.

## 2. Learning Objectives

By the end of this lesson, you should be able to:

1. Explain the meaning of a remote repository.
2. Differentiate between local and remote repositories.
3. Explain the purpose of Git remotes.
4. Understand the meaning of `origin`.
5. Add, inspect, rename, and remove remote connections.
6. Explain the difference between `push`, `fetch`, and `pull`.
7. Clone an existing remote repository.
8. Explain forks and pull requests.
9. Understand how collaborators contribute to a GitHub repository.
10. Describe a basic collaborative GitHub workflow.

## 3. Local Repository vs Remote Repository

### Local Repository

A local repository is the Git repository stored on your computer.

It contains:
- Project files.
- Git commit history.
- Branches.
- Configuration and other Git metadata.

For example:

`C:\xampp\htdocs\SIWES_SPMS`

This is the location of our local Student Profile Management System repository.

### Remote Repository

A remote repository is a Git repository hosted on another computer or online platform.

For example, a repository hosted on GitHub.

It allows developers to:
- Back up their code online.
- Share their work.
- Access their projects from different computers.
- Collaborate with other developers.
- Review and manage contributions.

### Main Differences

| Local Repository | Remote Repository |
|---|---|
| Stored on your computer. | Hosted on a remote server or platform. |
| Can be accessed without internet. | Usually accessed through a network connection. |
| Used for local development. | Used for sharing and collaboration. |
| Contains local commits and branches. | Contains commits and branches pushed to it. |

Remember: Git is the version control system, while GitHub is a platform that hosts Git repositories and provides collaboration features.

## 4. Understanding Git Remotes

A remote is a named connection to another Git repository.

Git uses remote names to identify where changes should be fetched from or pushed to.

The most common remote name is:

`origin`

`origin` is simply a conventional name. It is not a special Git command or a reserved server.

When a repository is cloned, Git normally creates a remote named `origin` that points to the repository from which it was cloned.

### Viewing Configured Remotes

Command:

```bash
git remote
```

Displays the names of configured remotes.

Command:

```bash
git remote -v
```

Displays remote names and their associated URLs.

Example output:

```text
origin  https://github.com/username/project.git (fetch)
origin  https://github.com/username/project.git (push)
```

The output shows that `origin` is configured for both fetching and pushing.

### Adding a Remote

Command:

```bash
git remote add origin https://github.com/username/project.git
```

Explanation:

- `git`: invokes Git.
- `remote`: manages remote repository connections.
- `add`: creates a new remote connection.
- `origin`: gives the connection a name.
- The URL identifies the remote repository.

Replace the example URL with the actual URL of your GitHub repository.

### Changing a Remote URL

Command:

```bash
git remote set-url origin https://github.com/username/new-project.git
```

This changes the URL associated with the remote named `origin`.

### Renaming a Remote

Command:

```bash
git remote rename origin upstream
```

This renames the remote connection from `origin` to `upstream`.

### Removing a Remote

Command:

```bash
git remote remove origin
```

This removes the remote connection from your local Git configuration.

It does not delete the actual repository hosted on GitHub.

## 5. Understanding Git Push

`git push` sends local commits to a remote repository.

It is commonly used when a developer wants to publish their local work to GitHub.

Command:

```bash
git push origin main
```

Explanation:

- `push`: sends local commits to a remote.
- `origin`: identifies the remote repository.
- `main`: identifies the branch being pushed.

For a newly created local branch, you can use:

```bash
git push -u origin feature-branch
```

The `-u` option sets the upstream tracking relationship.

This allows you to use `git push` and `git pull` more conveniently on that branch in future operations.

Important: A push can be rejected if the remote contains changes that your local branch does not have, or if you lack permission to push.

## 6. Understanding Git Fetch

`git fetch` downloads information about changes from a remote repository without automatically integrating those changes into your current local branch.

Command:

```bash
git fetch origin
```

This retrieves updates from the remote named `origin`.

It updates remote-tracking references, such as:

`origin/main`

It does not automatically merge those changes into your current branch.

To inspect changes after fetching, you can use:

```bash
git log HEAD..origin/main --oneline
```

This displays commits reachable from `origin/main` that are not reachable from your current `HEAD`.

You can also compare changes using:

```bash
git diff HEAD origin/main
```

## 7. Understanding Git Pull

`git pull` retrieves changes from a remote repository and integrates them into the current local branch.

A common command is:

```bash
git pull origin main
```

In its usual configuration, Git pull performs a fetch followed by an integration operation, commonly a merge. It can also be configured to rebase instead.

### Difference Between Fetch and Pull

| Git Fetch | Git Pull |
|---|---|
| Downloads remote updates. | Downloads and integrates remote updates. |
| Does not automatically merge into the current branch. | Normally integrates changes into the current branch. |
| Gives you an opportunity to inspect changes first. | Updates your current branch as part of the operation. |

A useful habit is to fetch first when you want to inspect remote changes before integrating them.

## 8. Understanding Git Clone

Cloning creates a local copy of an existing remote repository.

Command:

```bash
git clone https://github.com/username/project.git
```

Git will:

1. Download the repository.
2. Create a local project directory.
3. Retrieve the available repository history.
4. Set up a remote connection, normally named `origin`.

To clone into a directory with a different name:

```bash
git clone https://github.com/username/project.git my-project
```

After cloning, enter the project directory:

```bash
cd my-project
```

Inspect the remote connection:

```bash
git remote -v
```

### Clone vs Download ZIP

Cloning retrieves Git repository history and establishes a remote connection.

Downloading a ZIP file normally gives you a snapshot of the project files without the repository's Git history or remote configuration.

For development and collaboration, cloning is generally the appropriate choice.

## 9. Understanding Forks

A fork is a GitHub-hosted copy of another user's repository under your own GitHub account.

Forking is especially useful when you want to contribute to a project but do not have permission to push directly to its repository.

A typical fork workflow is:

1. Open the original repository on GitHub.
2. Click the Fork option.
3. Create a copy under your GitHub account.
4. Clone your fork to your computer.
5. Create a working branch.
6. Make and commit changes.
7. Push the branch to your fork.
8. Open a pull request against the original repository.

A fork is a GitHub feature. It is not the same as creating a Git branch.

### Fork vs Branch

| Fork | Branch |
|---|---|
| A separate GitHub-hosted repository copy. | A separate line of development within a repository. |
| Commonly used when contributing to external projects. | Commonly used for developing individual features or fixes. |
| Can belong to a different GitHub account. | Belongs to the same repository. |

## 10. Understanding Pull Requests

A pull request (PR) is a GitHub collaboration feature used to propose changes from one branch or repository to another.

It allows developers to discuss, inspect, review, and approve proposed changes before they are merged.

A pull request commonly includes:

- A title describing the proposed change.
- A description explaining what was changed.
- The source branch.
- The destination branch.
- A code comparison.
- Review comments and discussions.

### Basic Pull Request Workflow

1. Create a feature branch.
2. Make changes to project files.
3. Commit the changes.
4. Push the branch to GitHub.
5. Open the repository on GitHub.
6. Create a pull request.
7. Review the proposed changes.
8. Request or receive approval where required.
9. Merge the pull request.
10. Update your local main branch.

A pull request does not automatically merge changes. A user with the necessary permissions must complete the merge.

## 11. Collaborators and Repository Permissions

A repository owner can invite other GitHub users to collaborate on a repository.

Depending on the repository and organization settings, permissions may include:

- Read: view and clone the repository.
- Triage: manage issues and certain discussions without write access.
- Write: contribute code and push branches.
- Maintain: manage many repository settings and activities without full administrative control.
- Admin: manage repository settings, access, and other administrative functions.

A collaborator with write access can normally push a feature branch, but repository protection rules may restrict direct pushes to particular branches.

### Why Use Feature Branches?

Developers should generally avoid making every change directly on the main branch.

Instead, each developer can create a separate feature branch.

Examples:

- `feature-registration`
- `feature-login`
- `fix-profile-validation`
- `docs-installation-guide`

This helps keep work organized and makes code review easier.

## 12. Authentication: Connecting Git to GitHub

Git commit identity and GitHub authentication are different things.

### Git Commit Identity

These settings identify the author and committer recorded in Git commits:

```bash
git config user.name
git config user.email
```

### GitHub Authentication

Authentication verifies that you are authorized to access a GitHub repository.

For HTTPS connections, Git Credential Manager or another supported authentication method may open a browser-based sign-in process.

For SSH connections, Git uses SSH keys.

Never place your GitHub password or personal access token directly inside a repository URL, source file, or public configuration file.

A commit showing the correct name and email does not, by itself, prove that you authenticated to GitHub using the corresponding account.

## 13. A Typical Collaborative GitHub Workflow

A simplified workflow for a developer working on an existing project is:

```text
1. Clone the repository
          |
          v
2. Create a feature branch
          |
          v
3. Write or modify code
          |
          v
4. Stage and commit changes
          |
          v
5. Push the feature branch
          |
          v
6. Open a pull request
          |
          v
7. Review proposed changes
          |
          v
8. Merge the pull request
          |
          v
9. Pull updated changes locally
```

Example commands:

```bash
git clone REPOSITORY_URL
cd PROJECT_FOLDER
git switch -c feature-example
git status
git add .
git commit -m "Add example feature"
git push -u origin feature-example
```

After the pull request is merged:

```bash
git switch main
git pull origin main
```

Replace the example names with the actual repository, folder, and branch names.

## 14. Important GitHub and Git Terms

| Term | Meaning |
|---|---|
| Remote | A named connection to another Git repository. |
| Origin | The conventional name for the default remote. |
| Upstream | A remote-tracking relationship or a remote commonly used to refer to the original project in a fork workflow. |
| Push | Sends local commits to a remote repository. |
| Fetch | Downloads remote updates without integrating them into the current branch. |
| Pull | Fetches and integrates remote changes. |
| Clone | Creates a local copy of a remote repository. |
| Fork | Creates a GitHub-hosted copy of another repository under your account. |
| Pull Request | A proposal to merge changes into another branch or repository. |
| Collaborator | A user granted access to contribute to a repository. |
| Remote-tracking branch | A local reference representing the state of a branch on a remote. |

## 15. Best Practices

1. Pull or fetch remote updates before starting work when appropriate.
2. Use feature branches for separate tasks.
3. Write meaningful commit messages.
4. Push your work regularly.
5. Review changes before creating a pull request.
6. Do not expose passwords, tokens, or private keys.
7. Do not overwrite other developers' work carelessly.
8. Communicate with collaborators before making significant changes.
9. Keep your local branches synchronized with the remote repository.
10. Use pull requests to make code review part of the development process.

## 16. Knowledge Check

Answer these questions in your own words:

1. What is a remote repository?
2. What is the difference between a local repository and a remote repository?
3. What does `origin` mean?
4. What is the purpose of `git remote -v`?
5. Explain the difference between `git push` and `git fetch`.
6. What happens when you execute `git pull`?
7. What is the difference between cloning and downloading a ZIP file?
8. What is a fork?
9. What is a pull request?
10. Why should developers use feature branches?
11. What is the difference between Git commit identity and GitHub authentication?
12. Why should a developer inspect changes before merging a pull request?

## 17. Day 4 Learning Outcomes

After completing this lesson and the practical exercise, you should be able to:

- Connect a local Git repository to a remote repository.
- Inspect and manage remote connections.
- Push local commits to GitHub.
- Fetch and pull remote changes.
- Clone existing GitHub repositories.
- Explain forks and pull requests.
- Understand how collaborators work together on a GitHub project.

**End of Day 4 Lesson.**

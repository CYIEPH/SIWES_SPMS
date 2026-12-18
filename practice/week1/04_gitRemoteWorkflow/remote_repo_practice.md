
# Day 4 Practical: Working with GitHub Remote Repositories

## 1. Practical Overview

### Objective

The purpose of this exercise is to practise connecting a local Git repository to GitHub and performing basic remote repository operations.

You will create a separate practice repository, connect it to GitHub, push changes, clone the repository, and simulate a collaborative development workflow.

### Important Note

This exercise must be performed in a separate practice repository.

Do not use your main `SIWES_SPMS` project repository for the initial experiments. We want to practise remote operations without accidentally changing or disrupting the actual project.

### Requirements

- A GitHub account.
- Git installed on your computer.
- Visual Studio Code.
- Internet connection.
- PowerShell or the VS Code integrated terminal.

## 2. Create a GitHub Practice Repository

1. Sign in to GitHub.
2. Click the New repository option.
3. Enter this repository name:

   `week1-day4-remote-practice`

4. Add a description:

   `A practical exercise on GitHub remote repositories and collaboration.`

5. Choose Public or Private.
6. Do not initialize the repository with a README, `.gitignore`, or license. We will create the local repository first.
7. Click Create repository.

Keep the GitHub page open because you will need the repository URL.

It should look similar to:

`https://github.com/YOUR_USERNAME/week1-day4-remote-practice.git`

Replace `YOUR_USERNAME` with your actual GitHub username.

## 3. Create a Local Practice Repository

Open PowerShell.

Move to a suitable location. For example:

```powershell
cd C:\
```

Create a practice directory:

```powershell
mkdir GitHub-Remote-Practice
```

Enter the directory:

```powershell
cd GitHub-Remote-Practice
```

Initialize Git:

```powershell
git init
```

Check the current branch:

```powershell
git branch --show-current
```

If your initial branch is not `main`, rename it:

```powershell
git branch -M main
```

Set the identity for this practice repository:

```powershell
git config --local user.name "YOUR_GITHUB_USERNAME"
git config --local user.email "YOUR_VERIFIED_GITHUB_EMAIL"
```

Replace the placeholders with the appropriate name and email for the GitHub account you intend to use.

Check the configuration:

```powershell
git config --local --list
```

Remember: these commands configure the identity recorded in commits. GitHub authentication is handled separately.

## 4. Create Your First Project File

Create a file named:

`README.md`

You can create it using VS Code:

```powershell
code .
```

In the folder, create `README.md` and insert:

```markdown
# GitHub Remote Practice

This repository is for practising Git and GitHub remote operations.

## Objectives

- Create a local Git repository.
- Connect it to GitHub.
- Push local commits.
- Clone a remote repository.
- Practise feature branches.
- Understand collaborative workflows.

## Status

The project is currently being used for Week 1, Day 4 Git practice.
```

Save the file.

Return to the terminal.

Check the repository status:

```powershell
git status
```

Stage the README:

```powershell
git add README.md
```

Commit the file:

```powershell
git commit -m "Add initial practice README"
```

Inspect the commit:

```powershell
git log --oneline
```

## 5. Connect the Local Repository to GitHub

Copy the HTTPS URL of the GitHub repository you created.

Add it as a remote:

```powershell
git remote add origin https://github.com/YOUR_USERNAME/week1-day4-remote-practice.git
```

Replace the example URL with your actual repository URL.

Inspect the remote:

```powershell
git remote
```

Then:

```powershell
git remote -v
```

Expected output should resemble:

```text
origin  https://github.com/YOUR_USERNAME/week1-day4-remote-practice.git (fetch)
origin  https://github.com/YOUR_USERNAME/week1-day4-remote-practice.git (push)
```

You have now connected your local repository to GitHub.

## 6. Push Your Local Repository to GitHub

Execute:

```powershell
git push -u origin main
```

Git may request authentication.

Follow the browser-based sign-in or other supported authentication process.

After the push succeeds:

1. Open your GitHub repository in the browser.
2. Refresh the page.
3. Confirm that `README.md` appears.
4. Open the commit history and confirm that your commit is present.

The `-u` option establishes an upstream tracking relationship between your local `main` branch and `origin/main`.

For subsequent pushes from a branch with an upstream configured, you can normally run:

```powershell
git push
```

## 7. Practise Remote Inspection

Run:

```powershell
git remote -v
```

Run:

```powershell
git branch -a
```

Run:

```powershell
git status
```

Answer these questions:

1. What is the name of your remote?
2. What URL does it point to?
3. Which local branch are you currently using?
4. What does `origin/main` represent?
5. What is the difference between `main` and `origin/main`?

## 8. Make a New Local Change and Push It

Open `README.md`.

Add the following section at the bottom:

```markdown
## Remote Repository Practice

This section was added locally and pushed to GitHub.

It demonstrates how local changes can be published to a remote repository.
```

Save the file.

Stage and commit the change:

```powershell
git add README.md
git commit -m "Update README with remote practice notes"
```

Push the change:

```powershell
git push
```

Refresh GitHub and confirm that the new section appears.

## 9. Create and Push a Feature Branch

Create a new branch:

```powershell
git switch -c feature-contact
```

Create a file named:

`contact.md`

Insert:

```markdown
# Contact Information

This file was created to practise working with feature branches.

## Project

GitHub Remote Practice

## Purpose

Demonstrate how a developer can work on a separate branch without making changes directly to the main branch.
```

Save the file.

Check the status:

```powershell
git status
```

Stage and commit:

```powershell
git add contact.md
git commit -m "Add contact information file"
```

Push the feature branch:

```powershell
git push -u origin feature-contact
```

Open GitHub and inspect the repository's branch list.

You should see both:

- `main`
- `feature-contact`

The new file belongs to the feature branch. It has not yet been merged into `main`.

## 10. Open a Pull Request

On GitHub:

1. Open your practice repository.
2. Navigate to the Pull requests section.
3. Click New pull request.
4. Set the base branch to `main`.
5. Set the compare branch to `feature-contact`.
6. Inspect the proposed changes.
7. Click Create pull request.
8. Use this title:

   `Add contact information file`

9. Add a short description explaining what the branch introduces.
10. Create the pull request.

Review the changed files.

If everything is correct, merge the pull request using the GitHub interface.

For this personal practice repository, you can approve and merge your own pull request if the repository settings allow it.

## 11. Update Your Local Main Branch

After merging the pull request on GitHub, return to PowerShell.

Switch to `main`:

```powershell
git switch main
```

Pull the latest changes:

```powershell
git pull origin main
```

Inspect the files:

```powershell
dir
```

You should now see:

- `README.md`
- `contact.md`

The `contact.md` file is now part of your local `main` branch because the pull request was merged and the updated branch was pulled.

## 12. Practise Git Fetch

To understand `fetch`, we will make a change directly on GitHub.

1. Open the GitHub repository.
2. Make sure you are viewing the `main` branch.
3. Open `README.md`.
4. Use the GitHub edit option.
5. Add this section:

```markdown
## GitHub-Side Update

This section was added directly through the GitHub web interface.

It will be retrieved locally using Git fetch.
```

6. Commit the change on GitHub.

Now return to your local PowerShell terminal.

Run:

```powershell
git fetch origin
```

Inspect the commit history:

```powershell
git log HEAD..origin/main --oneline
```

You should see the remote commit that is not yet part of your current local `main` branch.

Compare your local branch with the remote-tracking branch:

```powershell
git diff HEAD origin/main
```

Notice that fetching has not automatically integrated the new changes into your local `main` branch.

Now integrate the changes:

```powershell
git merge origin/main
```

Alternatively, you could use:

```powershell
git pull origin main
```

Check the updated README file.

## 13. Practise Cloning

Now we will create another local copy of the same remote repository.

First, move outside the existing practice directory:

```powershell
cd C:\
```

Clone the repository:

```powershell
git clone https://github.com/YOUR_USERNAME/week1-day4-remote-practice.git GitHub-Remote-Clone
```

Enter the cloned folder:

```powershell
cd GitHub-Remote-Clone
```

Inspect the files:

```powershell
dir
```

Inspect the remote:

```powershell
git remote -v
```

Check the branch:

```powershell
git branch
```

You have now created another local copy of the same GitHub repository.

Compare the two directories:

- `C:\GitHub-Remote-Practice`
- `C:\GitHub-Remote-Clone`

Both are local copies of the same remote repository, but each has its own local Git working environment.

## 14. Understanding Forks and Collaboration

This section introduces a workflow that is commonly used when contributing to projects owned by other developers.

A fork creates a GitHub-hosted copy of another repository under your own account.

To observe this:

1. Find a public repository that permits forking.
2. Open the repository on GitHub.
3. Click Fork.
4. Create a fork under your GitHub account.
5. Inspect the fork's URL.

You do not need to modify or contribute to an external project for this exercise.

Observe the relationship between:

- The original repository.
- Your fork.
- The branches inside each repository.

Remember that a fork and a branch are not the same thing.

## 15. Optional Collaborative Exercise with a Second Account

If you have access to another GitHub account, you can practise a basic collaboration workflow.

1. Use one account to own a separate test repository.
2. Invite the second account as a collaborator.
3. Accept the invitation using the second account.
4. Clone the repository using the second account's authenticated GitHub access.
5. Create a feature branch.
6. Add a Markdown file describing a proposed project feature.
7. Commit and push the branch.
8. Open a pull request.
9. Review and merge the pull request using the repository owner's account, if permitted.

This exercise helps demonstrate how multiple developers can contribute to one repository.

Do not use this exercise to test permissions on the main SIWES project unless you intentionally want to do so.

## 16. Final Verification

In your original practice directory, run:

```powershell
git status
```

Run:

```powershell
git branch -a
```

Run:

```powershell
git remote -v
```

Run:

```powershell
git log --oneline --graph --all
```

Confirm that:

- Your local repository is connected to GitHub.
- Your commits have been pushed successfully.
- Your feature branch was pushed.
- Your pull request was created and merged.
- Your local `main` branch contains the merged changes.
- You successfully fetched and integrated a GitHub-side update.
- You successfully cloned the remote repository.

## 17. Assessment Questions

Answer these questions in your own words:

1. What is a remote repository?
2. What is the purpose of `git remote add`?
3. What does `git remote -v` display?
4. What is the purpose of `git push -u origin main`?
5. What is the difference between `git fetch` and `git pull`?
6. What is the purpose of `git clone`?
7. What is a pull request?
8. Why do developers use feature branches?
9. What is the difference between a fork and a branch?
10. Why should developers review changes before merging a pull request?
11. What happens to a remote repository when you run `git remote remove origin`?
12. Why is GitHub authentication different from Git commit identity?

## 18. Practical Completion Checklist

- [ ] Created a separate GitHub practice repository.
- [ ] Created a local Git repository.
- [ ] Configured the local Git identity.
- [ ] Added the GitHub repository as a remote.
- [ ] Inspected the remote connection.
- [ ] Pushed local commits to GitHub.
- [ ] Created and pushed a feature branch.
- [ ] Opened and merged a pull request.
- [ ] Updated the local main branch.
- [ ] Practised fetching remote changes.
- [ ] Cloned the repository into another directory.
- [ ] Explored the concept of forking.

**End of Day 4 Practical.**

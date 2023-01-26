# Welcome to the Coop-de-Gras developer wiki!

## Getting started - development environment setup
1. Download and install Unity 2021.3.17f1 and GitHub Desktop.
2. Clone the repo and pull main
_Note: Never commit directly to main! Before you start making code changes, create a branch from the Issue you are working._
3. Open the project folder (also the repo folder) in Unity and ensure everything opens correctly

## Branch naming and pull request approval process

### Branch names
When creating a new branch, use the following naming format:
```**<USERNAME>/<ISSUE-TITLE>**```
_ex:Kharjai/main-menu-ui_

This format allows us to find branches easily and associate them to developers by name quickly.

### Pull request process: Create
After your code changes are complete, create a pull request into main (or whichever branch is appropriate). 

* Add yourself as an Assignee
* Add any other developer as a Reviewer

### Pull request process: Review
If you are assigned as a Reviewer on a pull request, read through the code changes and understand them before approving.

* Add comments with questions or suggestions for the PR creator to address
* Once all conversations are resolved and the code changes are acceptable, Approve the PR

### Pull request process: Complete
After the Reviewer has approved the PR, make sure to **squash and merge**. This deletes the working branch and completes the PR.
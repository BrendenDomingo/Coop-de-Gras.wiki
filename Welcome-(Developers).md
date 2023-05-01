# Welcome to the Coop-de-Gras developer wiki!

## GitHub workflow

In general, using GitHub will allow us to track what gets done when very accurately. By adding a few extra steps to the workflow, we will add exponentially more quality to this project. Please follow these guidelines when working on Coop-de-Gras:

### Finding Work
To contribute, first locate any open Issues in the repo. Unassigned Issues should always be prioritized before new work. This prevents the GitHub Issues list from overpopulating and becoming untenable. 

If there are no Issues to work, then review the [Project Backlog](https://trello.com/b/4yxuBWi5/coop-de-gras) and create the appropriate Issues in GitHub to accomplish the Feature. Assign yourself to the Trello card and move it to In Progress.

### Creating an Issue
In GitHub, use the Issues tab to view, create, and track tasks for features and bugs.

[View Issues](https://github.com/BrendenDomingo/Coop-de-Gras/issues)

[Create an Issue](https://github.com/BrendenDomingo/Coop-de-Gras/issues/new)

* Add the proper Label to any new Issue you create (bug or enhancement)
* If you start to work on an Issue, assign it to yourself and create the branch from the issue (this will link your branch to that issue and make visibility of the workflow automagical!)

### Creating a Branch
See [Branch naming and pull request approval process](https://github.com/BrendenDomingo/Coop-de-Gras/wiki/Welcome-(Developers)#branch-naming-and-pull-request-approval-process) below.

### Code Style
When making code changes for Coop-de-Gras, please use **Visual Studio 2022: Community Edition** (Enterprise or Professional are also fine, but most will probably use the Community edition). This project contains a _.editorconfig_ file which will add compiler warnings and informational tips when you create code that does not conform to the standard style rules. Please resolve all **warnings** before committing. Informational suggestions are not required to resolve, but should be at least considered.

## Workflow beyond development and GitHub

For all other project-related work that does not explicitly involve development and/or code changes, [view the team Trello board](https://trello.com/b/4yxuBWi5/coop-de-gras).

## Getting started - development environment setup

1. Download and install Unity 2021.3.17f1 and GitHub Desktop.
2. Clone the repo and pull main
_Note: Never commit directly to main! Before you start making code changes, create a branch from the Issue you are working._
3. Open the project folder (also the repo folder) in Unity and ensure everything opens correctly

## Branch naming and pull request approval process

### Branch names
When creating a new branch, use the following naming format:
`**<USERNAME>/<ISSUE-TITLE>**`

_ex:Kharjai/main-menu-ui_

This format allows us to find branches easily and associate them to developers by name quickly.

It is also acceptable to use the automatically-generated branch names from the Issues page.

### Pull request process: Create
After your code changes are complete and the remote is updated, create a pull request into main (or whichever branch is appropriate). 

* Add any other developer as a Reviewer

### Pull request process: Review
If you are assigned as a Reviewer on a pull request, read through the code changes and understand them before approving.

* Add comments with questions or suggestions for the PR creator to address
* *Any* suggestions that require updating the code requires that you *DO NOT* approve the pull request. Request that the author make changes before merging the code. This avoids having to make successor Issues for code changes related to the active Issue being worked.
* Once all conversations are resolved and the code changes are acceptable, Approve the PR

### Pull request process: Complete
After the Reviewer has approved the PR, make sure to **squash and merge** and **delete the source branch**.
# Git Cheat Sheet

## Initializing and Cloning
- **`git init`**: Initialize a new, empty local Git repository.
- **`git clone [url]`**: Download a repository from a remote server (like GitHub) to your local machine.

## Staging and Committing
- **`git status`**: Check the current state of the repository, including modified, staged, and untracked files.
- **`git add [file]`**: Add a changed file to the staging area to prepare it for a commit.
- **`git add .`**: Add all changed and new files in the current directory to the staging area.
- **`git commit -m "[message]"`**: Save the staged changes to the local repository with a descriptive message.
- **`git commit -am "[message]"`**: Simultaneously stage all tracked files and commit them.

## Branching
- **`git branch`**: List all branches in your local repository. The current branch has a `*` next to it.
- **`git branch [branch-name]`**: Create a new branch.
- **`git branch -M [branch-name]`**: Rename the current branch. (e.g., `git branch -M main`)
- **`git checkout [branch-name]`** or **`git switch [branch-name]`**: Switch your working directory to the specified branch.
- **`git checkout -b [branch-name]`** or **`git switch -c [branch-name]`**: Create a new branch and immediately switch to it.
- **`git merge [branch-name]`**: Combine the specified branch's history into your current working branch.

## Exploring History
- **`git log`**: List all the commits made to the repository.
- **`git log --oneline`**: View a more compact list of the commit history.
- **`git diff`**: See the exact line-by-line differences of unstaged changes.

## Configuration
- **`git config --global user.name "[name]"`**: Configure the author name to be attached to your commits.
- **`git config --global user.email "[email]"`**: Configure the email address to be attached to your commits.

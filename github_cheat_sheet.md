# GitHub Cheat Sheet

## Remote Operations
- **`git remote add origin [url]`**: Connect your local repository to a remote GitHub repository.
- **`git remote -v`**: List the remote URLs that Git is currently connected to.
- **`git remote set-url origin [new-url]`**: Change the URL of an existing remote.

## Syncing with GitHub
- **`git push -u origin [branch-name]`**: Upload your local branch to the remote repository and set an "upstream" track (usually used on the very first push).
- **`git push`**: Upload new commits to the remote repository.
- **`git fetch`**: Download the latest changes from the remote repository without merging them into your local files.
- **`git pull`**: Fetch the latest changes from the remote repository and automatically merge them into your local branch.

## GitHub Collaboration Concepts
- **Forking**: Making a personal copy of someone else's repository on your GitHub account so you can experiment freely.
- **Pull Request (PR)**: A mechanism to ask the project maintainers to review and merge your completed code into their project.
- **Issues**: A built-in tracking system for bugs, feature requests, and tasks for a repository.
- **GitHub Actions**: A CI/CD feature that allows you to automate software workflows directly within GitHub (like testing and deploying).
- **Releases**: A way to package and provide software versions to users.

## Deleting Branches Remotely
- **`git push origin --delete [branch-name]`**: Delete a branch that exists on the remote GitHub repository.

Please follow these steps when proposing a change:

1. Create a new branch from an up-to-date `main` branch (`git switch main && git pull && git switch -c <branch-name>`).
2. Make your changes and verify tests and code style locally (`python -m pytest` and `python -m flake8`).
3. Commit your changes with a clear message, push the branch to `origin`, and open a Pull Request targeting `main`.
4. Explain what changed, why, and how it was tested in the PR description, and resolve any merge conflicts before merging.
5. Once merged, delete the merged branch and pull the latest changes into `main`.

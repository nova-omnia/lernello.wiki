
## Table of Contents
1. [Example](#branching-model-example)
2. [Branch Structure](#branch-structure)
3. [Reason](#reason)

## Branching Model Example
![image](https://github.com/user-attachments/assets/0fd9436e-71c3-4548-831b-05a03f6fd30e)


## Branch Structure:
**main:**
- The main branch is locked and contains only stable, production-ready code (deployed).
- No direct commits are allowed. Changes can only be merged into main via pull requests (PRs) from the dev branch.
- A pull request to main requires approval from all the other team members.

**dev:**
- The dev branch is the primary development branch where all new features, bug fixes, and other changes are merged.
- All work is integrated and tested here before being considered for release to main (before deployment).
- Pull requests to dev must be reviewed and approved by at least one team member.

**feature/bug branches:**

- These branches are short-lived and merged back into dev once the task is complete.
- For every new feature, bug fix, or task, a new branch is created from dev.
- Branch names follow the convention:
`feature/123-add-user-authentication`
`bugfix/456-fix-login-error`
- Changes are committed to the feature/bug branch using conventional commits to maintain a clear and consistent commit history. 
- Example commit messages:
`feat: add user authentication`
`fix: resolve login error`
`test: add unit tests for login functionality`
`docs: update README with authentication details`


## Reason
**1.Small, Focused Changes:**

Break down tasks into small, manageable issues to minimize merge conflicts and simplify reviews.

**2.Collaboration:**

Discuss changes with the team before merging into dev to ensure alignment and avoid conflicts.

**3.Code Reviews:**

All pull requests must be reviewed by at least one team member before merging.

**4.Conventional Commits:**

Use conventional commit messages to maintain a clear and consistent commit history.

**5.Automated Testing:**

Ensure all changes pass automated tests and CI checks before merging.
Creating small issues and the branches from them should prevent possible merge conflicts. 

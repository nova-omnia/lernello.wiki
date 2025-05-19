## Table of Contents
1. [Example](#branching-model-example)
2. [Branch Structure](#branch-structure)
3. [Reason](#reason)


## Branch Structure:
**main:**
- The main branch is locked and contains only stable, production-ready code (deployed).
- No direct commits are allowed. Changes can only be merged into main via pull requests (PRs) from the dev branch.
- A pull request to main requires approval from all the other team members.

**dev:**
- The dev branch is the primary development branch where all new features, bug fixes, and other changes are merged.
- All work is integrated and tested here before being considered for release to main (before deployment).
- Pull requests to dev must be reviewed and approved by at least one team member.

**Task branches:**
- Branches are created directly via GitHub for each issue/task and follow the naming convention:
  `123-fixing-issue`
- These are short-lived branches created from `dev` for each feature, bug fix, or change.
- Once complete, changes are merged back into `dev` via a pull request.

- All commits follow the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/#summary) format to maintain a clear and consistent history.
- Example commit messages:
  - `feat: add user authentication`
  - `fix: resolve login error`
  - `test: add unit tests for login functionality`
  - `docs: update README with authentication details`


## Reason
**1. Small, Focused Changes:**
Break down tasks into small, manageable issues to minimize merge conflicts and simplify reviews.

**2. Collaboration:**
Discuss changes with the team before merging into `dev` to ensure alignment and avoid conflicts.

**3. Code Reviews:**
All pull requests must be reviewed by at least one team member before merging.

**4. Conventional Commits:**
Use [Conventional Commit messages](https://www.conventionalcommits.org/en/v1.0.0/#summary) to maintain a clear and consistent commit history.

**5. Automated Testing:**
Ensure all changes pass automated tests and CI checks before merging.  
Creating small issues and branches from them should help avoid potential merge conflicts.

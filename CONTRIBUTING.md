# Contributing

## Workflow

1. Every change starts from an issue.
2. Update `main` locally: `git switch main`, then `git pull`.
3. Create a branch: `git switch -c <type>/<issue-number>-<short-description>`
4. Make small commits (see conventions below).
5. Push the branch and open a pull request into `main`.
6. Review your own diff in "Files changed", then squash and merge.
7. Delete the branch and update your local `main`.

`main` is protected: never commit to it directly.

## Branch names

`feat/`, `fix/`, `docs/`, `chore/`, `refactor/`, `test/`, `ci/`

Example: `docs/2-problem-and-scope`

## Commit messages (Conventional Commits)

`<type>(optional scope): <description>`

- Imperative mood, lowercase, no period, max 72 characters
- Examples: `feat(api): add job creation endpoint`, `docs: add data model diagram`

## Pull requests

- One issue per PR, as small as possible
- The description includes `Closes #<issue-number>`
- Squash and merge; the PR title becomes the commit message on `main`
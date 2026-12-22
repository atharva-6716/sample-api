# Sample API Project

## Project Overview

A sample API project demonstrating a professional Git workflow.

## Branching Strategy

- main: Stable release branch.
- develop: Integration branch for completed features.
- feature/*: Individual branches for new features.

## Feature Workflow

1. Create a feature branch from develop.
2. Implement changes using separate commits.
3. Push the feature branch to GitHub.
4. Create a pull request into develop.
5. Review and resolve conflicts before merging.
6. Merge develop into main through a second pull request.
7. Create an annotated version tag for the release.

## Git Commands Used

- git checkout develop
- git checkout -b feature/add-health-endpoint
- git add .
- git commit
- git push
- git merge
- git tag -a v1.0.0 -m "Release version 1.0.0"
- git push origin v1.0.0

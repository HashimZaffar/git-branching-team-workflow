# Git Team Workflow Practice

A beginner-friendly Git project to practice creating and managing repositories using a professional branching strategy.

This project demonstrates how to use:

- `main` for stable production-ready code
- `development` for ongoing integration work
- `feature/*` branches for isolated feature development

The goal is to simulate a real team collaboration workflow using Git.

---

## Project Purpose

This repository is designed to help beginners understand how development teams organize code changes safely and efficiently.

Instead of working directly on the main branch, changes are developed in separate branches and merged back in a structured way.

This project helps practice:

- creating a Git repository
- making commits
- creating and switching branches
- working with feature branches
- merging branches in the correct order
- following a clean team workflow

---

## Branching Strategy

This project follows a simple and common branching structure:

### `main`
The `main` branch contains the stable version of the project.

This branch should always be kept clean and production-ready.

### `development`
The `development` branch is used to combine and test ongoing work before it is merged into `main`.

New features are usually merged here first.

### `feature/*`
Feature branches are created from `development` for individual tasks or features.

Examples:

- `feature/add-homepage`
- `feature/add-footer`
- `feature/login-page`

Each feature branch should focus on one task only.

---

## Workflow Overview

The normal workflow is:

1. Start from `development`
2. Create a new feature branch
3. Make changes in the feature branch
4. Commit the changes
5. Merge the feature branch into `development`
6. After testing, merge `development` into `main`

### Visual Flow

```text
main
  ↑
development
  ↑
feature/add-homepage

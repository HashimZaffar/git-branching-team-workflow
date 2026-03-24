**Create and manage Git repositories using a proper branching strategy** with:

* `main`
* `development`
* `feature/...`

This setup is commonly used in real teams to keep work organized and safe.

---

# Goal

You will learn how to:

1. Create a Git repository
2. Understand what branches are
3. Set up `main`, `development`, and `feature` branches
4. Work on a feature safely
5. Merge changes back in the correct order
6. Simulate a real team workflow

---

# Before you start

You need:

* Git installed on your computer
* A terminal:

  * **Mac:** Terminal
  * **Windows:** Git Bash or PowerShell
  * **Linux:** Terminal

To check Git is installed, run:

```bash
git --version
```

If Git is installed, you will see something like:

```bash
git version 2.43.0
```

---

# Step 1: Understand what Git is

**Git** is a version control system.

That means Git helps you:

* track changes in your code or files
* go back to older versions
* work safely without breaking the main project
* collaborate with other people

Think of Git like a **history tracker** for your project.

---

# Step 2: Understand what a repository is

A **repository** (or repo) is your project folder that Git is tracking.

When you turn a normal folder into a Git repository, Git starts recording changes inside it.

---

# Step 3: Understand branches first

A **branch** is like a separate line of work.

Instead of changing the main project directly, you make changes in another branch.

This is useful because:

* `main` stays stable
* `development` collects ongoing work
* `feature/...` branches are for individual tasks

### Common branch meanings

**1. `main`**

* the stable production-ready branch
* should contain the cleanest version of the project

**2. `development`**

* where active development is combined
* new features are merged here first

**3. `feature/something`**

* used for one specific task or feature
* for example:

  * `feature/login-page`
  * `feature/navbar`
  * `feature/contact-form`

This is how real teams avoid chaos.

---

# Step 4: Create a project folder

Create a folder and move into it:

```bash
mkdir git-team-workflow
cd git-team-workflow
```

### What this does

* `mkdir` creates a new folder
* `cd` moves you into that folder

---

# Step 5: Initialize Git in the folder

Run:

```bash
git init
```

### What this does

This tells Git:

> “Start tracking this folder as a repository.”

You now have an empty Git repo.

---

# Step 6: Set your Git identity

Git needs to know who is making changes.

Run:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Example:

```bash
git config --global user.name "Muhammad Virk"
git config --global user.email "youremail@example.com"
```

### What this does

Every commit you make will include your name and email.

---

# Step 7: Check the current Git status

Run:

```bash
git status
```

### What this means

Git tells you:

* what branch you are on
* which files are tracked
* which files changed
* which files are ready to commit

At the moment, the repo is empty.

---

# Step 8: Create your first file

Create a file:

```bash
touch README.md
```

If `touch` does not work on Windows PowerShell, use:

```powershell
New-Item README.md -ItemType File
```

Now put some text inside `README.md`.

Example content:

```md
# Git Team Workflow Practice
This project is for learning Git branching strategies.
```

---

# Step 9: Add the file to Git

Run:

```bash
git add README.md
```

### What this does

This moves the file into the **staging area**.

The staging area is like a waiting room before a commit.

---

# Step 10: Make your first commit

Run:

```bash
git commit -m "Initial commit with README"
```

### What a commit is

A **commit** is a saved checkpoint in Git history.

You can think of it like:

> “Save this version permanently with a message.”

---

# Step 11: Rename the default branch to main

Sometimes Git starts with `master`. Modern practice is to use `main`.

Run:

```bash
git branch -M main
```

### What this does

It renames your current branch to `main`.

Check it with:

```bash
git branch
```

You should see:

```bash
* main
```

The `*` means you are currently on that branch.

---

# Step 12: Create the development branch

Now create a branch for active development:

```bash
git checkout -b development
```

### What this does

* creates a new branch called `development`
* switches you to it immediately

Check branches:

```bash
git branch
```

You should see something like:

```bash
* development
  main
```

---

# Step 13: Why development exists

In real projects, teams usually do **not** build features directly on `main`.

Instead:

* `main` = stable version
* `development` = integration branch
* feature branches come off `development`

This protects the stable version from unfinished work.

---

# Step 14: Create a feature branch from development

Now create a feature branch:

```bash
git checkout -b feature/add-homepage
```

### What this does

You are now working in an isolated branch for one feature only.

This is exactly how team members usually work.

---

# Step 15: Create a feature file

Create a simple HTML file:

```bash
touch index.html
```

Add this content:

```html
<!DOCTYPE html>
<html>
<head>
  <title>Home Page</title>
</head>
<body>
  <h1>Welcome to the project</h1>
</body>
</html>
```

---

# Step 16: Check the status again

Run:

```bash
git status
```

You should see `index.html` as an untracked file.

That means Git sees it, but is not yet tracking it in history.

---

# Step 17: Add and commit your feature work

Run:

```bash
git add index.html
git commit -m "Add homepage structure"
```

### What happened here

You saved your feature work inside the `feature/add-homepage` branch.

At this point:

* `main` does not have this work
* `development` does not have this work yet
* only the feature branch has it

This is safe and organized.

---

# Step 18: View branch history

Run:

```bash
git log --oneline --graph --all
```

### Why this is useful

This shows:

* commit history
* branch paths
* how branches split and merge

It helps you visualize the workflow.

---

# Step 19: Merge the feature branch into development

Once the feature is ready, switch back to `development`:

```bash
git checkout development
```

Now merge the feature branch:

```bash
git merge feature/add-homepage
```

### What merge means

A merge combines changes from one branch into another.

So now your feature becomes part of the `development` branch.

---

# Step 20: Delete the feature branch after merging

Once merged, you usually delete the feature branch because its job is done.

Run:

```bash
git branch -d feature/add-homepage
```

### Why delete it

This keeps your repo clean.

You can always see its history through commits even after deleting the branch.

---

# Step 21: Merge development into main

When testing is done and the development branch is stable, move those changes into `main`.

Switch to `main`:

```bash
git checkout main
```

Merge `development` into `main`:

```bash
git merge development
```

Now `main` has the finished feature.

---

# Step 22: Full workflow summary

This is the normal flow:

```text
main
  ↑
development
  ↑
feature/add-homepage
```

More practically:

1. Start from `development`
2. Create a feature branch
3. Work there
4. Commit changes
5. Merge feature into `development`
6. Later merge `development` into `main`

---

# Step 23: Simulate a second feature

Now let’s repeat the same process to make it feel real.

Switch to development:

```bash
git checkout development
```

Create a new feature branch:

```bash
git checkout -b feature/add-footer
```

Edit `index.html` and add:

```html
<footer>
  <p>Copyright 2026</p>
</footer>
```

Then run:

```bash
git add index.html
git commit -m "Add footer to homepage"
```

Merge it back:

```bash
git checkout development
git merge feature/add-footer
git branch -d feature/add-footer
```

Now the second feature is also part of `development`.

---

# Step 24: Why feature branches matter in teams

Imagine 3 team members are working:

* Person 1 works on login
* Person 2 works on dashboard
* Person 3 works on footer

If everyone edits `main` directly, things become messy.

Instead:

* `feature/login`
* `feature/dashboard`
* `feature/footer`

Each person works separately.
Later, everything is reviewed and merged safely.

This is why branching strategy is important.

---

# Step 25: Good naming conventions for feature branches

Use names like:

```bash
feature/user-login
feature/navbar-update
feature/contact-form
feature/payment-page
```

For bug fixes, teams often use:

```bash
bugfix/fix-header
hotfix/security-patch
```

### Meaning

* `feature/` = new functionality
* `bugfix/` = fixing a normal issue
* `hotfix/` = urgent fix, often for production

---

# Step 26: Useful Git commands you should know

### See current branch

```bash
git branch
```

### Switch branches

```bash
git checkout branch-name
```

### Or modern form

```bash
git switch branch-name
```

### Create and switch to a new branch

```bash
git checkout -b new-branch-name
```

### See status

```bash
git status
```

### Add all changed files

```bash
git add .
```

### Commit changes

```bash
git commit -m "Your message"
```

### Merge a branch

```bash
git merge branch-name
```

### Delete a branch

```bash
git branch -d branch-name
```

### See commit history

```bash
git log --oneline --graph --all
```

---

# Step 27: A real-world beginner workflow

Here is a practical workflow you can follow every time:

## Start new work

```bash
git checkout development
git pull origin development
git checkout -b feature/new-feature-name
```

## Work and save progress

```bash
git add .
git commit -m "Describe what you changed"
```

## Finish and merge

```bash
git checkout development
git merge feature/new-feature-name
git branch -d feature/new-feature-name
```

## Release stable code

```bash
git checkout main
git merge development
```

---

# Step 28: What “origin” means

When using GitHub or another remote platform, `origin` usually means the remote repository online.

For example:

* local repo = on your computer
* origin = on GitHub

You use commands like:

```bash
git push origin main
git pull origin development
```

But first, learn local branching well. Then GitHub becomes much easier.

---

# Step 29: Common mistakes beginners make

### 1. Working directly on `main`

Avoid this unless it is a very small personal project.

### 2. Forgetting to switch to `development` before creating a feature branch

Feature branches should usually start from `development`, not `main`.

### 3. Forgetting to commit before switching branches

Uncommitted changes can cause confusion.

### 4. Using unclear commit messages

Bad:

```bash
git commit -m "stuff"
```

Better:

```bash
git commit -m "Add footer section to homepage"
```

### 5. Keeping feature branches too large

A feature branch should focus on one task only.

---

# Step 30: Simple visual example

Here is the idea:

```text
main
 └── development
      ├── feature/add-homepage
      ├── feature/add-footer
      └── feature/add-login
```

Each feature branch starts from `development`, then goes back into `development`.

Later, when everything is stable, `development` goes into `main`.

---

# Step 31: Best practice for commits

A good commit should be:

* small
* clear
* meaningful

Examples:

```bash
git commit -m "Create homepage HTML structure"
git commit -m "Add footer links"
git commit -m "Fix typo in README"
```

This makes project history easier to understand.

---

# Step 32: What merge conflicts are

A **merge conflict** happens when Git does not know which change to keep.

Example:

* you changed line 5 in one branch
* another branch also changed line 5 differently

Git stops and asks you to decide.

This is normal in team collaboration.

You solve it by editing the file manually, then adding and committing again.

---

# Step 33: Why this matters for DevOps and real jobs

This workflow is important because in real software teams:

* developers rarely work directly on production code
* code changes are isolated first
* testing happens before release
* collaboration depends on branch discipline

If you understand this well, you are already learning a real professional workflow.

---

# Step 34: Mini practice exercise

Try this by yourself:

1. Create repo `team-practice`
2. Create `README.md`
3. Commit it on `main`
4. Create `development`
5. Create `feature/add-about-page`
6. Add `about.html`
7. Commit it
8. Merge into `development`
9. Merge `development` into `main`

That one exercise will teach you a lot.

---

# Step 35: Full command sequence in one place

Here is the full basic flow:

```bash
mkdir git-team-workflow
cd git-team-workflow
git init
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

touch README.md
git add README.md
git commit -m "Initial commit with README"
git branch -M main

git checkout -b development
git checkout -b feature/add-homepage

touch index.html
git add index.html
git commit -m "Add homepage structure"

git checkout development
git merge feature/add-homepage
git branch -d feature/add-homepage

git checkout main
git merge development
```


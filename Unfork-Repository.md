<!-- To see this file in a clean, formatted view, select ▼ in the upper-right corner of the editor pane, then select "Markdown Preview".-->

# Unfork Your CS-000 Repository

> [!WARNING]
> This page is under construction. Please check back later for specific guidance and resources.

## Table of Contents <!-- omit from toc -->

1. [Help and Support](#help-and-support)

## Overview

Did you accidentally click **Fork** on the [CS-000 course repository](https://github.com/GC-STEM/cs000)? No problem! You can correct this before continuing with your course setup.

Forking creates a copy of the course repository under your personal GitHub account. For example:

- **Original course repository:** `GC-STEM/cs000`
- **Your accidental fork:** `your-username/cs000`

The CS-000 Setup Tasks require you to create your own **private repository** named `cs000` that is not a fork. An existing fork with that name can interfere with the setup process.

You must first remove or rename the accidental fork.

> [!IMPORTANT]
> **Have you already changed files, completed activities, or started working in your forked repository?**
>
> - **No:** Follow [**Method 1**](#method-1-delete-your-fork-on-github-com-recommended) (Recommended) or [**Method 2**](#method-2-delete-your-fork-using-github-cli) to delete your unused fork.
> - **Yes:** Follow [**Method 3**](#method-3-preserve-your-work-before-deleting-your-fork) to preserve your work instead. Do not delete a repository containing work you want to keep.

## Method 1: Delete Your Fork on GitHub.com (Recommended)

Use this method if you accidentally forked the repository but have **not made any changes**.

You do not need to install Git or GitHub CLI.

1. Sign in to [GitHub.com](https://github.com).
2. Click your profile picture in the upper-right corner and select **Your repositories**.
3. Find and open the repository named `cs000`.
4. Verify that the repository belongs to **your GitHub account**, not `GC-STEM`, and shows that it was forked from `GC-STEM/cs000`.
5. Click the **Settings** tab.
6. On the **General** settings page, scroll down to **Danger Zone**.
7. Click **Delete this repository**.
8. Follow GitHub's confirmation steps. GitHub will ask you to acknowledge the consequences and enter the repository name.
9. Confirm the deletion.

> [!CAUTION]
> **Delete only your accidental fork (`your-username/cs000`).**
>
> Deleting a repository removes its files and history from your GitHub account. Some deleted repositories can be restored, but you should not rely on recovery. Deleting your fork does **not** delete or change the original `GC-STEM/cs000` repository.

Once the fork has been deleted, continue with the [**1-1 Setup Tasks**](https://github.com/GC-STEM/cs000/wiki/1%E2%80%901-Setup-Tasks).

## Method 2: Delete Your Fork Using GitHub CLI

Use this method if GitHub CLI (`gh`) is already installed and authenticated on your computer.

You can run these commands in a terminal, including Bash or PowerShell.

### Step 1: Verify your GitHub account

Run:

<!-- ci:command-test id=setup-personal-repo fixture=empty-repos expect=repo -->
```shell
gh auth status
```

Check that GitHub CLI is signed in to the correct personal GitHub account.

### Step 2: Verify your accidental fork

Replace `your-username` with your actual GitHub username.

<!-- ci:command-test id=setup-personal-repo fixture=empty-repos expect=repo -->
```shell
gh repo view your-username/cs000 --json nameWithOwner,isFork,parent
```

Check that:

- `nameWithOwner` identifies your personal `cs000` repository.
- `isFork` is `true`.
- `parent` identifies `GC-STEM/cs000`.

**Stop if this information does not match.** You may be looking at a different repository.

### Step 3: Authorize repository deletion

GitHub CLI requires additional authorization to delete repositories.

Run:

<!-- ci:command-test id=setup-personal-repo fixture=empty-repos expect=repo -->
```shell
gh auth refresh -s delete_repo
```

Follow the authentication instructions if prompted.

### Step 4: Delete your fork

Replace `your-username` with your GitHub username.

<!-- ci:command-test id=setup-personal-repo fixture=empty-repos expect=repo -->
```shell
gh repo delete your-username/cs000
```

Read the confirmation message carefully and confirm the deletion.

> [!NOTE]
> We intentionally do not use the `--yes` option. This allows you to review GitHub's confirmation prompt before deleting the repository.

After deletion, continue with the [**1-1 Setup Tasks**](https://github.com/GC-STEM/cs000/wiki/1%E2%80%901-Setup-Tasks).

## Method 3: Keep Your Work and Unfork the Repository

Use this method if you have already made changes in your fork and want to keep them.

Rather than deleting your repository, you can rename it and remove its connection to the original course repository.

### Step 1: Rename your fork

1. Open your fork at `https://github.com/your-username/cs000`.
2. Select **Settings**.
3. Under **General**, find **Repository name**.
4. Change the name from `cs000` to `cs000-backup`.
5. Click **Rename**.

Your repository will now be named:

`your-username/cs000-backup`

This frees the name `cs000` for your new course repository.

Alternatively, if you already have GitHub CLI installed, run:

```shell
gh repo rename -R your-username/cs000 cs000-backup
```

### Step 2: Leave the fork network

Renaming a fork does not remove its connection to the original repository. To disconnect it:

1. Open your renamed `cs000-backup` repository on GitHub.com.
2. Select **Settings**.
3. Under **General**, scroll down to **Danger Zone**.
4. Click **Leave fork network**.
5. Read GitHub's warnings and confirm your choice.
6. Allow GitHub to finish separating the repository from its original fork network.

> [!WARNING]
> Leaving the fork network is permanent. GitHub preserves the repository's Git commits but removes certain associated information, such as issues, pull requests, and comments. Review the warnings before proceeding.
>
> GitHub permits this operation only for eligible public forks smaller than 1 GB that have no child forks. If the option is unavailable, contact your instructor before proceeding.

### Step 3: Make your backup private

Your original fork was public because the CS-000 course repository is public.

After the fork has been detached:

1. Open `your-username/cs000-backup`.
2. Select **Settings**.
3. Under **General**, scroll down to **Danger Zone**.
4. Select **Change visibility**.
5. Choose **Make private** and confirm the change.

If using GitHub CLI, you can change the visibility of the detached repository with:

```shell
gh repo edit your-username/cs000-backup --visibility private --accept-visibility-change-consequences
```

You now have a separate, private backup of your work.

Continue with the [**1-1 Setup Tasks**](https://github.com/GC-STEM/cs000/wiki/1%E2%80%901-Setup-Tasks) to create your new course repository.

## Frequently Asked Questions

**Can I use `git` to unfork my GitHub repository?**

No. Git manages files and version history, but it cannot delete a repository hosted on GitHub or remove its fork relationship.

Use GitHub.com or GitHub CLI (`gh`) to perform the repository operations described above.

**Can I just change my fork from public to private?**

No. GitHub does not allow you to change the visibility of a fork independently of its original repository. You must first detach the fork or create a separate repository.

**Can I select "Leave fork network" instead of deleting the fork?**

You can, if your fork is eligible. However, the detached repository will still be named `cs000`. You must also rename it to free that name for your course setup.

**What if I already cloned the fork to my computer?**

Deleting your fork on GitHub does not delete a local copy that you previously cloned.

If you have a local folder named `cs000`, rename it to `cs000-backup` before starting the Setup Tasks. Preserve any work you need before deleting or replacing local files.

**What if I cannot find the Settings tab or receive an error?**

Make sure you are signed in to the correct GitHub account and viewing a repository you own. If the problem continues, ask your instructor for help.

## Continue Your Course Setup

After you have deleted the unused fork or renamed and detached the fork containing your work, return to the course setup instructions:

[**CS-000: 1-1 Setup Tasks**](https://github.com/GC-STEM/cs000/wiki/1%E2%80%901-Setup-Tasks)

Follow those instructions to create and connect your own private course repository. **Do not click Fork again.**


<!-- ci:command-test id=setup-personal-repo fixture=empty-repos expect=repo -->
```bash

```


## Help and Support

- [**Support for Students**](https://github.com/GC-STEM/cs000/wiki/Support-for-Students)
- [**Support for Faculty**](https://github.com/GC-STEM/cs000-faculty/wiki/Support-for-Faculty)

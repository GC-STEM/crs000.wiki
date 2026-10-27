# CRS-000 | 1-1 Setup Tasks

In this activity, you will set up your **course development environment** (CDE). Complete these one-time setup tasks **before the end of Week 1** or before starting **Repository Activities**.

Complete these setup steps in order.

1. [Set up your GitHub account](#set-up-your-github-account)
2. [Set up the Course Development Environment](#set-up-the-course-development-environment)
3. [Set up your development tools](#set-up-your-development-tools)
4. [Set up your course repository](#set-up-your-course-repository)
5. [Temporary Holding Area](#temporary-holding-area)

## Set up your GitHub account

Start at the step that best describes your situation:

1. [**Create a GitHub account**](https://github.com/GC-STEM/atlas/wiki/GitHub-Setup#create-a-new-github-account): I don't have a GitHub account.

2. [**Configure your GitHub account**](https://github.com/GC-STEM/atlas/wiki/GitHub-Setup#configure-your-github-account): I already have a GitHub account, but haven't set it for up for SNHU coursework yet.

3. [**Verify your GitHub account**](https://github.com/GC-STEM/atlas/wiki/GitHub-Setup#verify-your-github-account): I already set up my GitHub account for SNHU coursework.

## Set up the Course Development Environment

Start at the step that best describes your situation:

1. **Install the SCB**: I have never installed the STEM Computing Baseline (SCB) on this computer. Follow the instructions for your operating system:

   - [Windows](https://github.com/GC-STEM/atlas/wiki/SCB-Setup-on-Windows)
   - [macOS](https://github.com/GC-STEM/atlas/wiki/SCB-Setup-on-macOS)
   - [Linux](https://github.com/GC-STEM/atlas/wiki/SCB-Setup-on-Linux)

1. **Configure the SCB**: I have installed the STEM Computing Baseline (SCB) on this computer but have not configure it for use. Follow the instructions for your operating system:

   - [Windows](https://github.com/GC-STEM/atlas/wiki/SCB-Setup-on-Windows)
   - [macOS](https://github.com/GC-STEM/atlas/wiki/SCB-Setup-on-macOS)
   - [Linux](https://github.com/GC-STEM/atlas/wiki/SCB-Setup-on-Linux)

1. **Verify the SCB**: I have already installed the STEM Computing Baseline (SCB) on this computer and want to ensure it is correctly set up.

    Copy and run the following command block to a terminal in your CDE. For help using a terminal, see [**Terminal Basics**](https://github.com/GC-STEM/atlas/wiki/Terminal-Basics).

    <!-- ci:command-test id=create-personal-repo fixture=existing-repo expect=repo -->
    ```bash
    cd "$HOME/Repos"
    bash --version
    pwsh --version
    git --version
    gh --version
    python -c "import sys; assert sys.version_info[:2] >= (3, 12), 'Python 3.12 or newer is required'; print(sys.version)"
    code --version
    git config --show-origin --get-regexp '^user\.(name|email)$'
    gh auth status
    ```

    **Expected output**: The command block should display the versions of Bash, PowerShell, Git, GitHub CLI, Python, and VS Code, as well as your Git user configuration and GitHub authentication status.

### Check your personal course repository

After installing and configuring the SCB, check whether you already have a `crs000` repository. An accidental fork can be recovered without deleting your Git history. **Do not fork the course repository:** forks of the public course repository are public and cannot be made private while they remain forks.

Run the following commands in a **Bash terminal** (**Git Bash** on Windows).

#### Verify your personal GitHub account

```bash
gh auth status --active --hostname github.com
gh api --hostname github.com user --jq '{login, type}'
```

Confirm that `login` is your personal GitHub username and `type` is `User`. Use this same account in your browser. If you are not signed in, run `gh auth login --hostname github.com --git-protocol https --web`. If a different saved account is active, run `gh auth switch --hostname github.com --user YOUR-USERNAME`, replacing `YOUR-USERNAME` with your username. Then repeat the check. **Stop if authentication fails or the account is incorrect.**

#### Find your existing repository

This check reads your account and repositories; it does not change them. Copy the entire block, including the parentheses.

```bash
(
  set -e
  course_user=$(gh api --hostname github.com user --jq 'select(.type == "User") | .login')
  [ -n "$course_user" ] || { echo "Stop: a personal GitHub account is required."; exit 1; }
  echo "Checking $course_user/crs000"
  course_repo=$(gh api --hostname github.com --paginate 'user/repos?affiliation=owner&per_page=100' --jq '.[] | select((.name | ascii_downcase) == "crs000") | .full_name')
  if [ -z "$course_repo" ]; then
    echo "No crs000 repository was found in this account."
  else
    gh api --hostname github.com "repos/$course_repo" --jq '{repository: .full_name, fork, private, parent: .parent.full_name, source: .source.full_name}'
  fi
)
```

| Result | What to do |
| --- | --- |
| No `crs000` repository found | Continue to [**Set up your development tools**](#set-up-your-development-tools). You will create your private repository later. |
| `fork: false`, `private: true` | Keep this independent private repository and its work. Continue to [**Set up your development tools**](#set-up-your-development-tools); reuse it later. |
| `fork: false`, `private: false` | If this is your course repository, follow [**Make your independent repository private**](#make-your-independent-repository-private). If it is unrelated work, ask your instructor before changing it. |
| `fork: true`, with `GC-STEM/crs000` as `parent` or `source` | Follow [**Recover an accidental fork**](#recover-an-accidental-fork). |
| A different fork source, an error, or unexpected output | Stop and ask your instructor for help. Do not delete or replace anything. |

A failed request is **not** evidence that a repository is absent. If you can see a private `crs000` repository in your browser but this check cannot find it, resolve the account or CLI access problem before continuing. The CLI must be allowed to access your private repositories.

#### Recover an accidental fork

Complete this part **only** for your personal fork of `GC-STEM/crs000`. Keep its name `crs000` so you can reuse it throughout these setup tasks.

1. **Preserve your work first.** Save open editor files, then copy any existing local course folder to a separate backup location, including hidden files such as `.git` and any uncommitted or untracked work. Do not delete or replace your existing folder.
2. Back up the fork's Git history, including its branches and tags, with the block below. If the backup folder already exists, stop and keep it; ask your instructor to help choose another backup location. This backup does not include GitHub issues, pull requests, or other website information. If you need that information or use Git LFS, ask your instructor to help back it up before proceeding.

   ```bash
   (
     set -e
     course_user=$(gh api --hostname github.com user --jq 'select(.type == "User") | .login')
     [ -n "$course_user" ] || exit 1
     mkdir -p "$HOME/Repos"
     [ ! -e "$HOME/Repos/crs000-fork-backup.git" ] || { echo "Stop: keep the existing backup folder."; exit 1; }
     git clone --mirror "https://github.com/$course_user/crs000.git" "$HOME/Repos/crs000-fork-backup.git"
   )
   ```

3. Continue only after the backup succeeds. In your browser, open **your** `crs000` repository. Check that its owner is your personal username and that it belongs to the course fork network.
4. Read [GitHub's fork-detachment guidance](https://docs.github.com/en/pull-requests/how-tos/work-with-forks/detaching-a-fork). **Detachment is permanent.** Git commits are retained, but repository metadata such as issues, pull requests, wikis, stars, and comments is lost. Review GitHub's complete warnings before deciding to proceed.
5. For an eligible fork—public, smaller than 1 GB, with no child forks—open **Settings → General → Danger Zone → Leave fork network**. Acknowledge the effects, enter the fork's name when prompted, and confirm. Wait for GitHub to finish.
6. Continue with **Make your independent repository private** below. Detaching alone does not make the repository private.

**Use GitHub's website for detachment.** Neither Git nor the GitHub CLI provides a `Leave fork network` command. Changing a local Git remote does not detach a GitHub fork.

**If the option is unavailable or you need to preserve website metadata:** stop and contact your instructor. Keep the fork, backup, and local work intact. Your instructor can help arrange an independent private copy or seek [GitHub Support guidance](https://support.github.com/). GitHub also documents a manual clone/delete/recreate method; because that deletes the fork and associated information, do not use it as an automatic recovery step.

#### Make your independent repository private

Use this part for a detached fork or an existing independent public course repository. First, repeat **Find your existing repository** and confirm that the correct personal repository now reports `fork: false`. If it still reports `true` or any check fails, stop.

Review [GitHub's visibility-change consequences](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/managing-repository-settings/setting-repository-visibility) before running this block. It refuses to change a repository that is still a fork.

```bash
(
  set -e
  course_user=$(gh api --hostname github.com user --jq 'select(.type == "User") | .login')
  [ -n "$course_user" ] || exit 1
  course_repo="$course_user/crs000"
  independent=$(gh api --hostname github.com "repos/$course_repo" --jq '.fork == false')
  [ "$independent" = true ] || { echo "Stop: the repository is still a fork."; exit 1; }
  gh repo edit "https://github.com/$course_repo" --visibility private --accept-visibility-change-consequences
  gh api --hostname github.com "repos/$course_repo" --jq '{repository: .full_name, fork, private}'
)
```

Confirm `fork: false` and `private: true` before continuing. If the CLI does not recognize the visibility flag or cannot make the change, use your repository's **Settings → General → Danger Zone → Change repository visibility → Make private**, then repeat the check. Ask your instructor if either method fails. Making a repository private cannot recall copies of work that were already public.

## Set up your development tools

{{SME TODO: Add overview of available course development environments. }}

### Local development environment

Install and configure the development tools on your own computer. You must have a publisher-supported version of your operating system and access to an administrator account to approve installations when required. You do not need to use an administrator account for your coursework after completing the setup.

- [**Windows**](https://github.com/GC-STEM/crs000/wiki/Setup-Windows)
- [**macOS**](https://github.com/GC-STEM/crs000/wiki/Setup-MacOS)
- [**Linux**](https://github.com/GC-STEM/crs000/wiki/Setup-Linux)

### Remote development environment

Use [{{remote development environment}}](./platforms/rde.md), the **{{recommended | required}} development environment** for this course. It serves as the reference environment for course instructions and examples.

Development tools are pre-installed. You just need to configure some personal settings.

### Cloud development environment

Use browser-based development tools with no installation. These options are useful if you **join the course late, need to get started quickly, or cannot install software** on your device (such as a work or library computer, Chromebook, or tablet).

These tools are generally better for **temporary or occasional use** than regular coursework. For long-term use, choose your course's recommended development environment.

- [**GitHub Codespaces**](./platforms/codespaces.md) — A full cloud development environment for writing, running, testing, and debugging code, including terminal access. **Monthly usage limits apply.**

- [**VS Code for Web**](./platforms/vscode.dev.md) — A free browser-based code editor for editing files and saving changes to GitHub. **Cannot run or debug code or execute terminal commands.** No usage limits.

## Set up your course repository

A [**GitHub repository**](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories) stores your course files and tracks changes to them. In this phase of the setup tasks, you will create or reuse two connected copies: one

1. In your course development environment (CDE)
2. In your personal GitHub account.

Run the following commands in a Bash terminal (**Git Bash** on Windows).

### Create your local copy

[Cloning a repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) copies its files and history to your computer or virtual desktop. Your local copy will remain connected to the official course repository through a [remote](https://docs.github.com/en/get-started/git-basics/managing-remote-repositories) named `upstream`, allowing you to receive course updates.

Choose **one** path:

- **You already have a local `crs000` folder:** keep and reuse it. Open a Bash terminal in that folder and run `git status` and `git remote -v`. Keep uncommitted and untracked files. If it is not a Git repository, is unrelated to this course, or is in a different location from `$HOME/Repos/crs000`, ask your instructor to help adapt these instructions. Do not clone over it or delete it.
- **You have no local folder, but already have an independent private `crs000` repository:** clone your personal repository with the block below. This brings down your existing work. Do not use the new-repository block after it.

  ```bash
  (
    set -e
    course_user=$(gh api --hostname github.com user --jq 'select(.type == "User") | .login')
    [ -n "$course_user" ] || exit 1
    ready=$(gh api --hostname github.com "repos/$course_user/crs000" --jq '.fork == false and .private == true')
    [ "$ready" = true ] || { echo "Stop: complete the repository recovery check first."; exit 1; }
    mkdir -p "$HOME/Repos"
    git clone "https://github.com/$course_user/crs000.git" "$HOME/Repos/crs000"
  )
  ```

- **You have neither a local folder nor a GitHub `crs000` repository:** run the following original-course clone block.

<!-- ci:command-test id=clone-course-repo fixture=empty-repos expect=repo -->
```bash
mkdir -p "$HOME/Repos"
git clone --origin upstream https://github.com/GC-STEM/crs000.git "$HOME/Repos/crs000" &&
  cd "$HOME/Repos/crs000" &&
  git remote -v
```

### Create your GitHub copy

Use the [GitHub CLI](https://docs.github.com/en/github-cli/github-cli/about-github-cli) to create a **private repository** in your personal GitHub account, or reconnect the independent private repository you already have. This repository belongs to you and will store your coursework indefinitely. **Do not create a second repository or delete an existing one.**

**Git** connects your local copy to your personal repository on GitHub through a remote named `origin`. You will use `origin` to save your work to GitHub and `upstream` to receive official course updates.

Repeat the earlier account and repository checks if you have changed terminals or signed in again. Then review the current folder and remotes:

```bash
cd "$HOME/Repos/crs000" &&
  git status &&
  git remote -v
```

The following block creates `crs000` only when the account listing confirms it is absent. It then checks that the repository is independent and private, and connects `origin` to your personal repository and `upstream` to `GC-STEM/crs000`. It accepts the usual HTTPS or SSH URLs for these two repositories. If an existing remote points somewhere else or has custom push settings, it stops so your instructor can help preserve that configuration.

<!-- ci:command-test id=create-personal-repo fixture=existing-repo expect=repo -->
```bash
(
  set -e
  cd "$HOME/Repos/crs000"
  repo_prefix=$(git rev-parse --show-prefix)
  [ -z "$repo_prefix" ] || { echo "Stop: this folder is not the repository root."; exit 1; }
  course_branch=$(git symbolic-ref --quiet --short HEAD)
  course_user=$(gh api --hostname github.com user --jq 'select(.type == "User") | .login')
  [ -n "$course_user" ] || exit 1
  course_repo="$course_user/crs000"
  personal_url="https://github.com/$course_repo.git"
  official_url="https://github.com/GC-STEM/crs000.git"

  if git config --get-regexp '^remote\.(origin|upstream)\.(pushurl|push|mirror)$'; then
    echo "Stop: ask your instructor to review the custom push settings."
    exit 1
  fi
  for remote in origin upstream; do
    if git remote | grep -qx "$remote"; then
      remote_url=$(git remote get-url --all "$remote")
      case "$remote:$remote_url" in
        origin:"$personal_url"|origin:"https://github.com/$course_repo"|origin:"git@github.com:$course_repo.git") ;;
        origin:"$official_url"|origin:"https://github.com/GC-STEM/crs000"|origin:"git@github.com:GC-STEM/crs000.git") ;;
        upstream:"$official_url"|upstream:"https://github.com/GC-STEM/crs000"|upstream:"git@github.com:GC-STEM/crs000.git") ;;
        *) echo "Stop: ask your instructor to review $remote ($remote_url)."; exit 1 ;;
      esac
    fi
  done

  existing_repo=$(gh api --hostname github.com --paginate 'user/repos?affiliation=owner&per_page=100' --jq '.[] | select((.name | ascii_downcase) == "crs000") | .full_name')
  if [ -z "$existing_repo" ]; then
    GH_HOST=github.com gh repo create "$course_repo" --private
  fi
  ready=$(gh api --hostname github.com "repos/$course_repo" --jq '.fork == false and .private == true')
  [ "$ready" = true ] || { echo "Stop: complete the repository recovery check first."; exit 1; }

  if git remote | grep -qx origin; then
    git remote set-url origin "$personal_url"
  else
    git remote add origin "$personal_url"
  fi
  if git remote | grep -qx upstream; then
    git remote set-url upstream "$official_url"
  else
    git remote add upstream "$official_url"
  fi
  git config remote.pushDefault origin
  git config "branch.$course_branch.pushRemote" origin
  git remote -v
  git fetch origin
  git push --set-upstream origin HEAD
)
```

**Expected result:** `origin` points to `https://github.com/YOUR-USERNAME/crs000.git` and `upstream` points to `https://github.com/GC-STEM/crs000.git`. Your current branch is uploaded to your private repository. Uncommitted and untracked files stay in your local folder; they are not uploaded by `git push`.

If the push is rejected because the GitHub copy contains different commits, **keep both copies and ask your instructor to help reconcile them**. Do not force-push, reset, or delete files to get past the error. If any command fails, resolve the error before continuing.

After a successful upload, star the official course repository and verify the final state:

```bash
(
  set -e
  course_user=$(gh api --hostname github.com user --jq 'select(.type == "User") | .login')
  [ -n "$course_user" ] || exit 1
  gh api --hostname github.com --method PUT user/starred/GC-STEM/crs000
  gh repo view "https://github.com/$course_user/crs000" --json nameWithOwner,isFork,isPrivate
  git -C "$HOME/Repos/crs000" remote -v
)
```

### Connect with GC-STEM

GitHub is also a social network where you can share ideas, explore projects, and learn from others. [GC-STEM](https://github.com/GC-STEM) is SNHU's official GitHub organization for its [online STEM degree programs](https://www.snhu.edu/online-degrees/stem), offering opportunities to connect with faculty and fellow students.

Run the following commands to [**follow GC-STEM**](https://docs.github.com/en/get-started/exploring-projects-on-github/following-organizations). You'll see its public activity, including new repositories and discussions, on your GitHub dashboard.

<!-- ci:command-test id=connect-with-gc-stem fixture=existing-repo expect=repo -->
```bash
cd "$HOME/Repos/crs000"
gh api graphql -f query='mutation($id:ID!){followOrganization(input:{organizationId:$id}){id}}' -f id="$(gh api orgs/GC-STEM --jq .node_id)"
```

---

## Temporary Holding Area

<!-- ci:command-test id={{unique-descriptive-test-name}} fixture={{empty-repos|existing-repo}} expect={{repo|part-a}} -->
```bash
code "$HOME/Repos/crs000"
```

> [!IMPORTANT]
> Now that you have completed setting up your platform, perform all remaining activities in your course development environment (CDE), not on GitHub.

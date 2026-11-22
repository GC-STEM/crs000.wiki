<!-- markdownlint-disable-file MD041 -->

## Prepare for CCE

This section provides instructions for preparing your Windows system for the Course Computing Environment (CCE).

### Switch out of S Mode

1. **Windows Edition**. Windows 10 or 11, any edition **not "in S Mode"**. [What's this?](https://support.microsoft.com/windows/experience/platform-variants/windows-10-and-windows-11-in-s-mode-faq) [How to check?](https://github.com/GC-STEM/soe/wiki/Troubleshoot-Win#verification-check-for-s-mode) [How to fix?](https://support.microsoft.com/windows/experience/platform-variants/switching-out-of-s-mode-in-windows)

1. **Windows OS build**. **17763** or later. [What's this?]() [How to check?]() [How to fix?]().

### Check for administrator privileges

1. **Administrator privileges**. [What's this?]() [How to check?]() [How to fix?]().

### Update Windows

### Create a restore point

### Check for WinGet

**WinGet** is the command-line interface (CLI) for the Windows Package Manager service. WinGet simplifies application management by allowing users to discover, install, upgrade, and configure software efficiently.

1. **WinGet installed**. [What's this?](https://learn.microsoft.com/windows/package-manager/) [How to check?]() [How to fix?]()

This step installs the **Microsoft App Installer** and the **Windows Package Manager**. The command , also called **WinGet**. , which downloads and installs applications through the `winget` command. Its **sources** are software catalogs. Updating them refreshes the package information used to find your STEM tools.

1. Installs or updates App Installer and WinGet, if needed.
2. Updates WinGet source catalog to ensure the latest package information is available.

**Procedure**. Enter the following command in the terminal and press **Enter**.

<!-- ci:command-test id=update-winget-sources fixture=empty-repos expect=repo -->
```powershell
$env:Path = [Environment]::GetEnvironmentVariable('Path','Machine') + ';' + [Environment]::GetEnvironmentVariable('Path','User') + ";$env:LOCALAPPDATA\Microsoft\WindowsApps"; if (-not (Get-Command winget -ErrorAction SilentlyContinue)) { Start-Process "ms-windows-store://pdp/?ProductId=9NBLGGH4NNS1"; Read-Host "In Microsoft Store, click Get to install App Installer. When finished, return here and press Enter" | Out-Null; Add-AppxPackage -RegisterByFamilyName -MainPackage Microsoft.DesktopAppInstaller_8wekyb3d8bbwe -ErrorAction SilentlyContinue }; if (Get-Command winget -ErrorAction SilentlyContinue) { winget --version; if ($LASTEXITCODE -eq 0) { winget source update --name winget } } else { Write-Warning "WinGet is unavailable. Verify that App Installer finished installing." }
```

### Check for Windows Terminal

**Windows Terminal** holds command-line sessions in tabs, much like a browser holds web pages in tabs. It lets you keep separate PowerShell sessions open for different STEM projects. This step installs or updates Terminal so it is available for later coursework. [Learn more](https://learn.microsoft.com/windows/terminal/).

**Procedure**. Copy the command block into the terminal and press **Enter**.

<!-- ci:command-test id=install-windows-terminal fixture=empty-repos expect=repo -->
```powershell
winget install --id Microsoft.WindowsTerminal -e --source winget --accept-source-agreements --accept-package-agreements
```

**Expected Output**. WinGet identifies Windows Terminal and reports a successful installation, or says it is already installed with no available update. The PowerShell prompt returns.

## Inst

## Install CCE

This section provides step-by-step instructions for installing the Course Computing Environment (CCE) using a terminal and Windows PowerShell.

### Open a Terminal

**Windows Terminal** is an application that provides a window for entering text commands. **PowerShell** is a **shell**—a program that reads and runs those commands. Working this way is called using the **command line**. [Learn more](https://learn.microsoft.com/windows/terminal/).

If this is your first time using a terminal, follow this guide in order. It walks you through each step and provides the exact commands to enter. For more background, you can review [Terminal Basics](Terminal-Basics) at any time.

If you have installed the SOE on another computer or are comfortable installing applications from the command line, [Quick Setup](Quick-Setup) provides an all-at-once installation option.

**Procedure**.

1. Open the **Power User menu** by pressing **Windows key (⊞) + X** or right-clicking **Start (⊞)**.
2. Select **Terminal** or **PowerShell**, depending on which is available on your system.
3. Check the **command prompt**, the line where you enter commands. If it does not start with `PS`, type `powershell` and press **Enter**.

**Expected Output**. You should see a PowerShell command prompt similar to `PS C:\Users\penmen>`. In this example, `penmen` is the Windows username. Your prompt may show your username. Once you have a prompt that starts with `PS`, you are ready to type or paste the commands from this guide. The prompt path is not critical; it simply shows the current working directory.

### Update WinGet sources

WinGet sources provide catalogs of available applications and fonts for installation or upgrade  through WinGet. The three default source names are `msstore`, `winget`,and `winget-font`. [Learn more](https://learn.microsoft.com/windows/package-manager/winget/source).

**Procedure**. Type the command into the terminal and press **Enter** to run the command.

<!-- ci:command-test id=update-winget-sources fixture=empty-repos expect=repo -->
```powershell
winget source update
```

**Expected Output**. WinGet lists the sources it updates and shows completion messages, often ending in `Done`. Each source finishes without an error, and the PowerShell prompt returns. [Learn more](https://learn.microsoft.com/windows/package-manager/winget/source).

> [!TIP]
> Manually type short commands. Doing so reinforces command syntax and helps you remember them. In addition, it is often faster to type them than to copy and paste.

### Install Git for Windows

**Git for Windows** provides Git, Git Bash, and other supporting tools for Windows. [Learn more](https://gitforwindows.org/).

**Git** is a version control system that records changes to files so you can review earlier work, track changes, and restore previous versions, if needed. [Learn more](https://git-scm.com/).

**Git Bash** provides GNU Bash (Bourne Again SHell) emulation environment for Windows, allowing you to run bash commands and other Unix-like utilities from the terminal, similar to a Linux or macOS environment. Bash is the primary command-line shell used in the Course Computing Environment (CCE). [Learn more](https://www.gnu.org/software/bash/).

**Procedure**. Click the copy icon (two squares overlapping) on the right side of the command block to copy the entire command to your clipboard. Then paste it into your terminal and press **Enter** to run the command.

<!-- ci:command-test id=install-git fixture=empty-repos expect=repo -->
```powershell
winget install --id Git.Git -e --source winget --accept-source-agreements --accept-package-agreements
if ((($gitUserPath = [Environment]::GetEnvironmentVariable('Path', 'User')) -split ';') -notcontains 'C:\Program Files\Git') { [Environment]::SetEnvironmentVariable('Path', ($gitUserPath + ';C:\Program Files\Git').Trim(';'), 'User') }
```

If a User Account Control (UAC) prompt appears, click **Yes** to allow the installation to proceed. [Learn more](https://learn.microsoft.com/windows/security/application-security/application-control/user-account-control/).

**Expected Output**. WinGet identifies Git and reports a successful installation, or says it is already installed with no available update. The PowerShell prompt returns.

> [!TIP]
> Copy and paste long commands. This reduces the chance of errors and saves time compared to typing them manually. Many websites and documentation provide a copy button for copying command blocks. When provided, use them to ensure you copy the entire command block correctly.

### Install GitHub CLI

**GitHub CLI** provides the `gh` command-line interface (CLI) for working with GitHub from your terminal. This CLI tool lets you manage repositories, report issues, and change settings on GitHub without leaving your terminal. [Learn more](https://cli.github.com/).

**Procedure**. Copy the command block into the terminal and press **Enter**.

<!-- ci:command-test id=install-github-cli fixture=empty-repos expect=repo -->
```powershell
winget install --id GitHub.cli -e --source winget --accept-source-agreements --accept-package-agreements
```

**Expected Output**. WinGet identifies GitHub CLI and reports a successful installation, or says it is already installed with no available update. The PowerShell prompt returns.

### Install PowerShell 7

**PowerShell** is a command-line shell and scripting language. A **script** is a saved set of commands that automates tasks, such as setting up a course repository. [Learn more](https://learn.microsoft.com/powershell/scripting/overview).

Windows includes **Windows PowerShell 5.1** (`powershell.exe`), which runs only on Windows. **PowerShell 7+** (`pwsh.exe`) is the newer edition for Windows, macOS, and Linux. We install PowerShell 7 to provide a consistent environment for the STEM setup and automation scripts used in this course. It installs alongside Windows PowerShell 5.1. [Learn more](https://learn.microsoft.com/powershell/scripting/install/installing-powershell-on-windows).

**Procedure**. Copy the command block into the terminal and press **Enter**.

<!-- ci:command-test id=install-powershell fixture=empty-repos expect=repo -->
```powershell
winget install --id Microsoft.PowerShell -e --source winget --accept-source-agreements --accept-package-agreements
```

**Expected Output**. WinGet identifies PowerShell and reports a successful installation, or says it is already installed with no available update. The PowerShell prompt returns.

### Install Python Install Manager

**Python Install Manager** (PIM) installs and manages Python interpreters—the software that runs Python code. Its `pymanager` command lets you install, list, update, and remove Python versions. As you progress to more advanced courses or projects, you may need more than one Python version. PIM helps you manage those versions when the need arises. [Learn more](https://docs.python.org/3/using/windows.html#python-install-manager).

**Procedure**. Copy the command block into the terminal and press **Enter**.

<!-- ci:command-test id=install-python-install-manager fixture=empty-repos expect=repo -->
```powershell
winget install --id Python.PythonInstallManager -e --source winget --accept-source-agreements --accept-package-agreements
```

**Expected Output**. WinGet identifies Python Install Manager and reports a successful installation, or says it is already installed with no available update. The PowerShell prompt returns.

### Install Visual Studio Code

**Visual Studio Code** (VS Code) is the most popular extensible code editor. A code editor is an application for writing and editing code and related documents. Extensible means it can be enhanced with extensions to support additional languages, tools, and workflows, allowing you to complete all your development tasks in one place. [Learn more](https://code.visualstudio.com/docs/setup/windows).

**Procedure**. Copy the command block into the terminal and press **Enter**.

<!-- ci:command-test id=install-visual-studio-code fixture=empty-repos expect=repo -->
```powershell
winget install --id Microsoft.VisualStudioCode -e --source winget --accept-source-agreements --accept-package-agreements
```

**Expected Output**. WinGet identifies Visual Studio Code and reports a successful installation, or says it is already installed with no available update. The PowerShell prompt returns.

### Refresh Terminal Path

When you type a command such as `git`, PowerShell uses **PATH** to find the program. PATH is a Windows setting that lists the folders to search.

The installers updated Windows’ saved PATH, but your terminal may still be using an older copy. This step refreshes it and checks your installation progress before you continue. [Learn more](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_environment_variables).

**Procedure**. Copy the command block into PowerShell and press **Enter**.

<!-- ci:command-test id=refresh-session-path fixture=empty-repos expect=repo -->
```powershell
$env:Path = [Environment]::GetEnvironmentVariable('Path','Machine') + ';' + [Environment]::GetEnvironmentVariable('Path','User'); Get-Command git, git-bash, gh, pwsh, pymanager, code
```

**Expected Output**. PowerShell displays a table listing all six commands without errors, as in the example below. The example uses `penmen` as the Windows user folder name. Your output will show current version numbers or `0.0.0.0`. In addition, your source paths may vary. Your output will also show your own user folder name instead of `penmen`. This is normal and expected. The key indicator of success is that all six commands appear without errors.

```text
CommandType Name           Version   Source
----------- ----           -------   ------
Application git.exe        2.56.0.4  C:\Program Files\Git\cmd\git.exe
Application git-bash.exe   2.56.0.4  C:\Program Files\Git\git-bash.exe
Application gh.exe         0.0.0.0   C:\Program Files\GitHub CLI\gh.exe
Application pwsh.exe       0.0.0.0   C:\Users\penmen\AppData\Local\Microsoft\...
Application pymanager.exe  0.0.0.0   C:\Users\penmen\AppData\Local\Microsoft\...
Application code.cmd       0.0.0.0   C:\Users\penmen\AppData\Local\Programs\...
```

If a command is not recognized, repeat that tool’s installation step. Then run this command block again. **Do not continue until all six commands appear without errors.**

---

### Install Python Interpreter

The **Python interpreter** is the program that reads and runs Python code. You will use it for tasks such as calculations, data analysis, and automation. The command below uses Python Install Manager to install the SOE Python version. [Learn more](https://docs.python.org/3/using/windows.html#installing-runtimes).

**Procedure**. Copy the command block into the terminal and press **Enter**.

<!-- ci:command-test id=install-python-interpreter fixture=empty-repos expect=repo -->
```powershell
pymanager exec -V:3.12 --version
```

**Expected Output**. Look for a line beginning with `Python 3.12`, followed by a patch number. The patch number will vary; the important part is that the interpreter reports version **3.12**. The PowerShell prompt returns.

### Install VS Code Extensions

**Extensions** are add-ons that give VS Code extra features. The extensions below provide support for Python and PowerShell, check code and spelling, keep formatting consistent, create diagrams, and preview or export Markdown documents. These features help you write and review STEM assignments. [Learn more](https://code.visualstudio.com/docs/configure/extensions/extension-marketplace).

**Procedure**. Copy the command block into PowerShell and press **Enter**. Wait for all extensions to finish and the PowerShell prompt to return.

<!-- ci:command-test id=install-vscode-extensions fixture=empty-repos expect=repo -->
```powershell
& { $soeNodeOptions = $env:NODE_OPTIONS; try { $env:NODE_OPTIONS = "$soeNodeOptions --disable-warning=DEP0169".Trim(); (Invoke-RestMethod "https://raw.githubusercontent.com/GC-STEM/soe/main/.vscode/extensions.json").recommendations | ForEach-Object { code --install-extension $_ --force } } finally { $env:NODE_OPTIONS = $soeNodeOptions } }
```

**Expected Output**. Each command names an extension and reports that it was successfully installed or is already installed. All commands should finish without an error.

### Next Steps

Congratulations on completing the step-by-step installation of the Course Computing Environment (CCE) on Windows. If you need to re-install the SOE on the same machine or a different one, consider following the [**Quick Setup**](Quick-Setup) guide.

You have not completed the SOE setup process yet. The next setup phase is to [**Configure the SOE**](Configure) with your personal information.

## Configure CCE

This section provides step-by-step instructions for configuring the Course Computing Environment (CCE) using a terminal and Windows PowerShell.

### Configure GitHub CLI

**Procedure**. Copy the command block into the terminal and press **Enter**. Follow the on-screen instructions to complete the authentication process.

<!-- ci:command-test id=gh-auth-login fixture=empty-repos expect=repo -->
```shell
gh auth login --clipboard --hostname github.com --git-protocol https --web
```

### Configure Git

**Procedure**. Copy the command block into a PowerShell terminal and press **Enter**.

<!-- ci:command-test id=git-config fixture=empty-repos expect=repo -->
```powershell
$user = gh api user | ConvertFrom-Json
git config --global user.name $(if ($user.name) { $user.name } else { $user.login })
git config --global user.email "$($user.id)+$($user.login)@users.noreply.github.com"
gh auth setup-git
git config --global --get-regexp '^user\.(name|email)$'
```

## Verify CCE

This section provides instructions for verifying the Course Computing Environment (CCE) using a terminal and Windows PowerShell.

**Procedure**. Copy the command block into the terminal and press **Enter**.

<!-- ci:command-test id=verify-soe-windows fixture=empty-repos expect=repo -->
```shell
winget --version
git --version
gh --version
pwsh --version
pymanager exec -V:3.12 --version
code --version
code --list-extensions
git config --global user.name
git config --global user.email
gh auth status --hostname github.com
```

**Expected Output**. Example output is shown below. Square brackets identify information specific to your computer or account. Version numbers, authentication details, and additional extensions may differ. Check that PowerShell is version 7 or later, Python is version 3.12, your account details are correct, and all required extensions appear for the Course Computing Environment (CCE).

```text
[PS C:\Users\username]> winget --version
v1.29.380
[PS C:\Users\username]> git --version
git version 2.56.0.windows.4
[PS C:\Users\username]> gh --version
gh version 2.103.3 (2026-10-26)
https://github.com/cli/cli/releases/tag/v2.103.3
[PS C:\Users\username]> pwsh --version
PowerShell 7.6.9
[PS C:\Users\username]> pymanager exec -V:3.12 --version
Python 3.12.10
[PS C:\Users\username]> code --version
1.144.1
261c84cb1eddf11235f9e2c921425e9663fbe556
x64
[PS C:\Users\username]> git config --global user.name
[Your GitHub Username]
[PS C:\Users\username]> git config --global user.email
[Your GitHub UserID + Username]@users.noreply.github.com
[PS C:\Users\username]> gh auth status --hostname github.com
github.com
  ✓ Logged in to github.com account [Your GitHub Username] (keyring)
  - Active account: true
  - Git operations protocol: https
  - Token: gho_************************************
  - Token scopes: 'gist', 'read:org', 'repo', 'workflow'
[PS C:\Users\username]> code --list-extensions
bierner.github-markdown-preview
bierner.markdown-checkbox
bierner.markdown-emoji
bierner.markdown-footnotes
bierner.markdown-preview-github-styles
charliermarsh.ruff
editorconfig.editorconfig
hediet.vscode-drawio
ms-python.debugpy
ms-python.python
ms-python.vscode-pylance
ms-python.vscode-python-envs
ms-vscode.powershell
streetsidesoftware.code-spell-checker
yzane.markdown-pdf
```

## Appendices

### Quick Setup

This section provides a single command block for setting up the Course Computing Environment (CCE) using a terminal and Windows PowerShell.

```shell
winget source update
winget install --id Git.Git -e --source winget --accept-source-agreements --accept-package-agreements
winget install --id GitHub.cli -e --source winget --accept-source-agreements --accept-package-agreements
winget install --id Microsoft.PowerShell -e --source winget --accept-source-agreements --accept-package-agreements
winget install --id Python.PythonInstallManager -e --source winget --accept-source-agreements --accept-package-agreements
winget install --id Microsoft.VisualStudioCode -e --source winget --accept-source-agreements --accept-package-agreements
$env:Path = [Environment]::GetEnvironmentVariable('Path','Machine') + ';' + [Environment]::GetEnvironmentVariable('Path','User')
pymanager install 3.12 --quiet
git clone https://github.com/GC-STEM/soe.git "$HOME/Repos/_shared/soe"
(Get-Content "$HOME/Repos/_shared/soe/.vscode/extensions.json" -Raw | ConvertFrom-Json).recommendations | ForEach-Object { code --install-extension $_ }
```

### Terminal Basics

### Update CCE

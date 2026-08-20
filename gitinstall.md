# Installing Chocolatey and Git Bash Without Administrator Rights

This guide explains how to install:

- **Chocolatey** — a package manager used to install software from the command line.
- **Git for Windows** — which includes **Git Bash**, a terminal that provides a Linux-like command-line environment on Windows.

The installation is designed for users who **do not have administrator privileges**.

---

# Before You Start

You will need:

- A Windows computer.
- Access to PowerShell.
- Internet access.
- Permission to install software in your personal user folder.

No administrator account is required.

> **Note**
>
> If your company uses security or application-control policies, some installers or programs may still be blocked. In that case, contact your IT department.

---

# Part 1 — Open PowerShell

1. Press the **Windows key**.
2. Search for:

```text
PowerShell
```

3. Open **Windows PowerShell**.

You do **not** need to select **Run as Administrator**.

You should see a window similar to:

```text
Windows PowerShell
PS C:\Users\YourName>
```

---

# Part 2 — Install Chocolatey Without Administrator Rights

Chocolatey is normally installed system-wide and may require administrator privileges.

In this guide, Chocolatey will instead be installed only for your user account.

It will be installed in:

```text
C:\Users\YourName\AppData\Local\chocolatey
```

## Step 1 — Set the Chocolatey Installation Location

Copy and paste the following command into PowerShell:

```powershell
$env:ChocolateyInstall = "$env:LOCALAPPDATA\chocolatey"

[Environment]::SetEnvironmentVariable(
    "ChocolateyInstall",
    $env:ChocolateyInstall,
    "User"
)
```

This tells Chocolatey to install inside your personal Windows account.

---

## Step 2 — Allow the Installation Script to Run

Run:

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force
```

This change applies only to the current PowerShell window.

---

## Step 3 — Download and Install Chocolatey

Run:

```powershell
[System.Net.ServicePointManager]::SecurityProtocol =
    [System.Net.ServicePointManager]::SecurityProtocol -bor 3072

Invoke-Expression (
    (New-Object System.Net.WebClient).DownloadString(
        'https://community.chocolatey.org/install.ps1'
    )
)
```

Wait for the installation to finish.

Chocolatey should be installed in a location similar to:

```text
C:\Users\YourName\AppData\Local\chocolatey
```

---

# Part 3 — Add Chocolatey to Your PATH

The Windows `PATH` variable tells PowerShell where to look for programs.

Add Chocolatey's `bin` directory to your personal PATH:

```powershell
$chocoBin = "$env:LOCALAPPDATA\chocolatey\bin"

$userPath = [Environment]::GetEnvironmentVariable("Path", "User")

if ($userPath -notlike "*$chocoBin*") {
    [Environment]::SetEnvironmentVariable(
        "Path",
        "$userPath;$chocoBin",
        "User"
    )
}
```

Close PowerShell completely.

Then open a **new PowerShell window**.

---

# Part 4 — Check That Chocolatey Works

Run:

```powershell
choco --version
```

You should see a version number, for example:

```text
2.x.x
```

You can also check where Chocolatey is installed:

```powershell
where.exe choco
```

The expected result should look similar to:

```text
C:\Users\YourName\AppData\Local\chocolatey\bin\choco.exe
```

If you see this, Chocolatey is installed successfully.

---

# Part 5 — Install Git and Git Bash

Git for Windows includes:

- Git
- Git Bash
- Git command-line tools

We will install Git in your personal user directory:

```text
C:\Users\YourName\AppData\Local\Programs\Git
```

## Step 1 — Define the Installation Location

Run:

```powershell
$target = "$env:LOCALAPPDATA\Programs\Git"
```

## Step 2 — Install Git

Run:

```powershell
choco install git -y --install-arguments "/DIR=`"$target`""
```

Wait for the installation to complete.

Git should be installed in:

```text
C:\Users\YourName\AppData\Local\Programs\Git
```

---

# Part 6 — Restart PowerShell

After installing Git, close all open PowerShell windows.

Then open a new PowerShell window.

This is important because Windows needs to reload the updated environment variables.

---

# Part 7 — Verify Git Installation

Run:

```powershell
git --version
```

You should see something similar to:

```text
git version 2.xx.x.windows.x
```

Check where Git is located:

```powershell
where.exe git
```

The result should look similar to:

```text
C:\Users\YourName\AppData\Local\Programs\Git\cmd\git.exe
```

---

# Part 8 — Verify Git Bash

Git Bash should now be installed.

The executable is normally located at:

```text
C:\Users\YourName\AppData\Local\Programs\Git\git-bash.exe
```

You can start it from PowerShell using:

```powershell
& "$env:LOCALAPPDATA\Programs\Git\git-bash.exe"
```

You may also search for:

```text
Git Bash
```

from the Windows Start Menu.

---

# Part 9 — Verify That Git Works in a New Shell

Close your current terminal.

Open a new PowerShell window and run:

```powershell
git --version
```

Then open Git Bash and run:

```bash
git --version
```

Both should display the installed Git version.

---

# Expected Installation Locations

After completing this guide, the important files should be located approximately here.

## Chocolatey

```text
C:\Users\YourName\AppData\Local\chocolatey\
```

Chocolatey executable:

```text
C:\Users\YourName\AppData\Local\chocolatey\bin\choco.exe
```

## Git

```text
C:\Users\YourName\AppData\Local\Programs\Git\
```

Git executable:

```text
C:\Users\YourName\AppData\Local\Programs\Git\cmd\git.exe
```

Git Bash executable:

```text
C:\Users\YourName\AppData\Local\Programs\Git\git-bash.exe
```

---

# Troubleshooting

## `choco` Is Not Recognized

Close PowerShell and open it again.

Then run:

```powershell
where.exe choco
```

If Chocolatey is installed but still not found, check:

```powershell
[Environment]::GetEnvironmentVariable("Path", "User")
```

The following folder should appear somewhere in the output:

```text
C:\Users\YourName\AppData\Local\chocolatey\bin
```

---

## `git` Is Not Recognized

Close all PowerShell windows and open a new one.

Then run:

```powershell
where.exe git
```

The expected location is:

```text
C:\Users\YourName\AppData\Local\Programs\Git\cmd\git.exe
```

You can also check your user PATH:

```powershell
[Environment]::GetEnvironmentVariable("Path", "User")
```

---

## Chocolatey Reports a Pending Reboot

You may see a warning mentioning a pending system reboot.

If possible, restart your computer before continuing.

If you cannot restart because of company restrictions, Chocolatey may still work, but some software installations could fail until Windows is restarted.

---

## Company Security Restrictions

On a company-managed computer, software may be blocked by:

- Windows security policies.
- Application Control.
- Antivirus software.
- Corporate IT restrictions.

If an installer reports that it has been blocked by an application-control policy, you may need assistance from your IT department.

---

# Final Verification

Run the following commands:

```powershell
choco --version
where.exe choco

git --version
where.exe git
```

If all four commands return valid results, the installation is complete.

You now have:

- Chocolatey installed for your user account.
- Git installed without administrator privileges.
- Git Bash available.

The main installation locations are:

```text
%LOCALAPPDATA%\chocolatey
```

and:

```text
%LOCALAPPDATA%\Programs\Git
```
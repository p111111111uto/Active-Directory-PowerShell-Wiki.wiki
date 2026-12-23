The commands in this wiki belong to a PowerShell module named `ActiveDirectory`. A module is a package of related commands. This one is part of Microsoft's Remote Server Administration Tools (RSAT).

## Check whether the module is installed

```powershell
Get-Module -ListAvailable -Name ActiveDirectory
```

| Part | Meaning |
|---|---|
| `Get-Module` | Lists PowerShell modules |
| `-ListAvailable` | Includes every installed module. Without it, only modules already loaded in this session are listed |
| `-Name ActiveDirectory` | Limits the results to this module |

If the module is installed, the result resembles this:

![PowerShell listing the ActiveDirectory module, version 1.0.1.0](images/module-check.png)

| Column | Meaning |
|---|---|
| `ModuleType` | How the module is packaged. `Manifest` is expected |
| `Version` | The module version |
| `ExportedCommands` | The commands that the module provides. The list is cut off to fit the window |

If nothing is returned, the module is not installed.

## Install the module

Open PowerShell with **Run as administrator**, then use the command for your operating system.

### Windows 10 or 11

Requires the Pro, Enterprise or Education edition.

```powershell
Add-WindowsCapability -Online -Name 'Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0'
```

| Part | Meaning |
|---|---|
| `Add-WindowsCapability` | Installs an optional Windows feature |
| `-Online` | Targets the Windows installation that is currently running. It does not refer to the internet |
| `-Name` | The exact name of the feature |
| `Rsat.ActiveDirectory.DS-LDS.Tools` | The RSAT tools for AD Domain Services (DS) and Lightweight Directory Services (LDS) |
| `~~~~0.0.1.0` | The rest of the full name. The tildes separate fields that are empty for this feature, and `0.0.1.0` is its version |

### Windows Server

```powershell
Install-WindowsFeature -Name RSAT-AD-PowerShell
```

| Part | Meaning |
|---|---|
| `Install-WindowsFeature` | Installs a server role or feature. Available only on Windows Server |
| `-Name RSAT-AD-PowerShell` | The feature that contains the AD module |

> **Note:** On a managed computer, the organization may block this installation or provide it through a software portal. Error `0x800f0950` usually means that Windows could not download the feature from Windows Update.

## Test the connection

```powershell
Get-ADDomain | Select-Object -Property DNSRoot, DistinguishedName
```

| Part | Meaning |
|---|---|
| `Get-ADDomain` | Retrieves information about the current domain |
| `\|` | Passes the result to the next command |
| `Select-Object -Property` | Keeps only the listed properties |
| `DNSRoot` | The domain name, such as `example.com` |
| `DistinguishedName` | The same domain written as a DN, such as `DC=example,DC=com` |

If the domain name is displayed, setup is complete. If an error is displayed, see [Troubleshooting](Troubleshooting#connection-errors).

> **Note:** Many guides begin with `Import-Module ActiveDirectory`, which loads the module manually. PowerShell normally loads it automatically the first time one of its commands is used.

## Permissions

| Action | Requirement |
|---|---|
| Install the module | Local administrator rights on the computer |
| Read information from AD | A standard domain account is usually sufficient |
| Change information in AD | Rights granted in AD, either through a group or by delegation |

**Run as administrator** provides rights on the local computer only. It does not provide additional rights in AD.

## Use a separate administrative account

Many organizations issue administrators a second account for making changes. To run a command as that account:

```powershell
$admin = Get-Credential
Get-ADUser -Identity jsmith -Credential $admin
```

| Part | Meaning |
|---|---|
| `Get-Credential` | Opens a prompt for a username and password |
| `$admin =` | Stores the answer in a variable named `admin`, for reuse in this session |
| `Get-ADUser -Identity jsmith` | The command to run: here, retrieve the user `jsmith` |
| `-Credential $admin` | Runs this one command as the stored account |

Next: [Basic command structure](Basic-Command-Structure)

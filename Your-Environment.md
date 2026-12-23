**The commands and parameters come from Microsoft's module, so they are essentially the same in every environment. The values given to those parameters depend on how each organization has configured AD.** For example, `-Path` always means "create the object here," but each organization has its own OUs.

## Find your values

The commands in this section are read-only. Two elements appear in most of them:

| Part | Meaning |
|---|---|
| `(command).Property` | Runs the command and returns only that property |
| `\| Select-Object -Property` | Displays only the listed properties |

### Domain and OUs

```powershell
(Get-ADDomain).DistinguishedName
Get-ADOrganizationalUnit -Filter * | Select-Object -Property DistinguishedName
```

| Line | Returns | Where it is used |
|---|---|---|
| 1 | `Get-ADDomain` returns the domain, and `.DistinguishedName` its DN, such as `DC=example,DC=com` | The end of every DN |
| 2 | `Get-ADOrganizationalUnit` returns the DN of every OU. `-Filter *` means "all" | `-Path`, `-SearchBase` and `-TargetPath` |

### Default locations

```powershell
(Get-ADDomain).UsersContainer
(Get-ADDomain).ComputersContainer
```

| Line | Returns |
|---|---|
| 1 | Where new users are created when `-Path` is omitted |
| 2 | Where computers are placed when they join the domain without an existing account |

### Sign-in suffixes

```powershell
(Get-ADForest).UPNSuffixes
```

`Get-ADForest` retrieves information about the forest. `UPNSuffixes` lists the additional values allowed after the `@` in a UPN. An empty result means that none were added, and the domain name itself is used.

### Password policy

```powershell
Get-ADDefaultDomainPasswordPolicy
Get-ADUserResultantPasswordPolicy -Identity jsmith
```

Line 1, `Get-ADDefaultDomainPasswordPolicy`, shows the default policy for the domain. Line 2, `Get-ADUserResultantPasswordPolicy`, shows whether a separate, *fine-grained* policy applies to one user. If line 2 returns nothing, the default policy applies.

| Property in the result | Meaning |
|---|---|
| `MinPasswordLength` | The minimum number of characters |
| `ComplexityEnabled` | Whether a mix of character types is required |
| `PasswordHistoryCount` | How many previous passwords cannot be reused |
| `MaxPasswordAge` | How long a password remains valid |
| `LockoutThreshold` | Failed attempts allowed before a lockout. `0` means accounts never lock |
| `LockoutDuration` | How long a lockout lasts. `00:00:00` means until an administrator unlocks the account |

### Domain controllers

```powershell
Get-ADDomainController -Filter * | Select-Object -Property Name, Site
```

`Get-ADDomainController -Filter *` returns every domain controller. These are the servers that can be named in `-Server`. `Site` is the network location, as defined in AD, to which each server belongs.

### Recycle Bin

```powershell
Get-ADOptionalFeature -Filter 'Name -like "Recycle*"' | Select-Object -Property Name, EnabledScopes
```

| Part | Meaning |
|---|---|
| `Get-ADOptionalFeature` | Lists AD features that must be turned on separately |
| `'Name -like "Recycle*"'` | Limits the list to names beginning with "Recycle" |
| `EnabledScopes` | Where the feature is active. An empty value means that it is off |

This determines whether [deleted objects can be restored](Moving-and-Deleting-AD-Objects#restore-a-deleted-object).

### Naming conventions

Review an existing account that is configured correctly, and follow its pattern:

```powershell
Get-ADUser -Identity jsmith -Properties * | Format-List
```

`Get-ADUser` retrieves the account, `-Properties *` includes every property, and `Format-List` displays one per line.

> **Security:** Domain names, OU structures and usernames are useful to attackers. Keep real values in private notes, not in a public repository.

## What varies between organizations

| Area | How it differs | Effect on commands |
|---|---|---|
| Usernames | `jsmith`, `jane.smith`, or an employee number | `-Identity`, `-SamAccountName` |
| Group names | Prefixes such as `SG-` or `APP-` | `-Identity`, `-Name` |
| Populated attributes | `Department` or `Title` may be blank, or controlled by an HR system | Filters may miss users, and manual changes may be overwritten |
| Additional attributes | Products such as Microsoft Exchange add attributes, for example `extensionAttribute1` | [`-Replace`](User-Account-Administration#attributes-without-their-own-parameter) is required to set them |
| Microsoft Entra ID | AD may synchronize to the cloud for Microsoft 365 | Changes appear in the cloud after a delay |
| Delegated rights | Administrators may be limited to certain OUs | The same command can succeed for one person and fail for another |
| Module version | Newer versions of Windows occasionally add parameters | `Get-Command -Name New-ADUser -Syntax` lists what the installed version supports |

Next: [Finding objects](Finding-Objects)

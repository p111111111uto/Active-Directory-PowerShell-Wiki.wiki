Each computer joined to the domain has an account in AD, with its own password that Windows manages automatically. The commands on this page change that account. They do not change the computer itself.

**On this page:** [The $ in names](#the--in-computer-names) | [View](#view-a-computer) | [Search](#search-for-computers) | [Create](#create-a-computer-account) | [Edit](#edit-a-computer) | [Disable or enable](#disable-or-enable-a-computer) | [Move](#move-a-computer) | [Delete](#delete-a-computer) | [Repair trust](#repair-the-trust-relationship)

## The $ in computer names

The SamAccountName of a computer ends with a dollar sign. The computer `PC-012` has the account name `PC-012$`.

| Command type | Examples | Value for `-Identity` or `-Members` |
|---|---|---|
| Specific to computers | `Get-ADComputer`, `Set-ADComputer`, `Remove-ADComputer` | `PC-012` |
| Shared by all accounts | `Disable-ADAccount`, `Add-ADGroupMember` | `'PC-012$'` |

Enclose the name in single quotation marks when it includes the `$`, so that PowerShell treats the symbol as text.

## View a computer

```powershell
Get-ADComputer -Identity PC-012 -Properties OperatingSystem, LastLogonDate, Description
```

| Part | Meaning |
|---|---|
| `Get-ADComputer` | Retrieves a computer account |
| `-Identity PC-012` | The computer to retrieve |
| `-Properties` | Requests properties that are not returned by default |
| `OperatingSystem` | The version of Windows, as reported by the computer |
| `LastLogonDate` | When the **computer** last authenticated to the domain. It can be about 14 days behind |
| `Description` | Administrative notes |

## Search for computers

```powershell
Get-ADComputer -Filter 'Name -like "PC-*"'
Get-ADComputer -Filter 'OperatingSystem -like "*Server*"' -Properties OperatingSystem
Search-ADAccount -AccountInactive -TimeSpan 90.00:00:00 -ComputersOnly
```

| Line | Finds |
|---|---|
| 1 | Computers whose name begins with `PC-`. `-Filter` sets the condition, and `-like` compares with a pattern |
| 2 | Computers running Windows Server |
| 3 | Computers with no recorded sign-in for 90 days. `Search-ADAccount` finds accounts by status, `-AccountInactive` selects unused ones, `-TimeSpan` sets the period, and `-ComputersOnly` excludes users |

A computer that is powered off, in storage or away from the network also appears inactive. Confirm its status before removing it.

## Create a computer account

Joining a computer to the domain normally creates its account. Creating the account in advance, called **prestaging**, ensures that it begins in the correct OU.

```powershell
$newComputer = @{
    Name           = 'PC-012'
    SamAccountName = 'PC-012$'
    Path           = 'OU=Workstations,DC=example,DC=com'
    Description    = 'Front desk workstation'
}
New-ADComputer @newComputer
```

| Setting | Meaning | Depends on the environment? |
|---|---|---|
| `Name` | The computer name. The computer must have exactly this name when it joins. Use 15 characters or fewer | **Yes**, naming convention |
| `SamAccountName` | The account name, ending with `$` | Follows the name |
| `Path` | The DN of the OU in which to create the account | **Yes** |
| `Description` | Administrative notes | No |

The list is stored in `$newComputer`, and `@newComputer` passes it to `New-ADComputer`. See [splatting](Basic-Command-Structure#splatting). The person joining the computer needs rights to the prestaged account, so confirm the local procedure first.

## Edit a computer

```powershell
Set-ADComputer -Identity PC-012 -Description 'Front desk workstation, replaced January 2027'
```

`Set-ADComputer` modifies the account, and `-Description` replaces the existing text.

## Disable or enable a computer

```powershell
Disable-ADAccount -Identity 'PC-012$'
Enable-ADAccount -Identity 'PC-012$'
```

`Disable-ADAccount` prevents the computer from authenticating to the domain, so domain users cannot sign in to it while it is connected to the network. `Enable-ADAccount` reverses this. These commands are shared with user accounts, so the `$` is required.

## Move a computer

```powershell
Get-ADComputer -Identity PC-012 | Move-ADObject -TargetPath 'OU=Retired,DC=example,DC=com'
```

| Part | Meaning |
|---|---|
| `Get-ADComputer ... \|` | Finds the computer and passes it on. `Move-ADObject` does not accept a computer name directly |
| `Move-ADObject` | Moves an object to another OU |
| `-TargetPath` | The DN of the destination OU |

The new OU may apply different Group Policy settings.

## Delete a computer

```powershell
Remove-ADComputer -Identity PC-012
```

`Remove-ADComputer` deletes the account, after asking for confirmation. If the computer is still in use, domain users can no longer sign in to it reliably until it rejoins the domain.

### "Only on a leaf object" error

A *leaf object* has nothing stored beneath it. This error means that the computer account contains other objects, often its **BitLocker recovery keys**. These keys unlock an encrypted drive when normal startup fails.

Save any keys that are still needed. Then delete the account and everything beneath it:

```powershell
Get-ADComputer -Identity PC-012 | Remove-ADObject -Recursive
```

`Remove-ADObject` deletes any type of object, and `-Recursive` includes everything stored beneath it.

## Repair the trust relationship

The error "The trust relationship between this workstation and the primary domain failed" means that the password stored on the computer no longer matches the one in AD. Deleting the account is usually unnecessary.

Sign in to the **affected computer** with a local administrator account, open **Windows PowerShell** as administrator, and run:

```powershell
Test-ComputerSecureChannel -Repair -Credential (Get-Credential)
```

| Part | Meaning |
|---|---|
| `Test-ComputerSecureChannel` | Tests the trusted connection between this computer and the domain. Available in Windows PowerShell 5.1, not in PowerShell 7 |
| `-Repair` | Attempts to fix the connection if the test fails |
| `-Credential (Get-Credential)` | Requests a domain account that has permission to reset the computer |

The result is `True` when the connection works.

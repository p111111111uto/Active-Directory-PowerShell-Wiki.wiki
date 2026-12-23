The commands on this page are read-only. Examples use `Get-ADUser`; `Get-ADGroup` and `Get-ADComputer` accept the same `-Identity`, `-Filter`, `-Properties` and `-SearchBase` parameters.

```mermaid
flowchart LR
    Q{"What is known?"}
    Q -- "Username" --> I["Get-ADUser -Identity"]
    Q -- "Another detail<br/>name, email, department" --> F["Get-ADUser -Filter"]
    Q -- "Account status<br/>locked, expired, inactive" --> S["Search-ADAccount"]
```

## Look up one user

```powershell
Get-ADUser -Identity jsmith
```

`-Identity` requires a [unique identifier](Basic-Command-Structure#the--identity-parameter), usually the username. The command returns one user, or an error if no match exists.

## Request additional properties

A limited set of properties is returned by default. Request others with `-Properties`:

```powershell
Get-ADUser -Identity jsmith -Properties Title, LastLogonDate | Select-Object -Property Name, Title, LastLogonDate
```

| Part | Meaning |
|---|---|
| `-Properties Title, LastLogonDate` | **Retrieves** these properties from AD, in addition to the default ones |
| `\|` | Passes the user to the next command |
| `Select-Object -Property Name, Title, LastLogonDate` | **Displays** only these properties |

The two parameters have similar names but different purposes. If `Select-Object` lists a property that was not retrieved, the column is blank even when AD contains a value.

## Search with a filter

`-Filter` returns every object that meets a condition:

```powershell
Get-ADUser -Filter 'Name -like "*Smith*"'
```

| Part | Meaning |
|---|---|
| `-Filter` | Begins the search condition |
| `' '` | Single quotation marks enclose the entire condition |
| `Name` | The property to check |
| `-like` | Compares using a pattern |
| `"*Smith*"` | The pattern: "Smith" with any characters before or after it |

More examples:

```powershell
Get-ADUser -Filter 'UserPrincipalName -eq "jsmith@example.com"'
Get-ADUser -Filter 'Department -eq "IT" -and Enabled -eq $true'
Get-ADUser -Filter 'whenCreated -ge "2026-12-01"'
```

| Line | Finds |
|---|---|
| 1 | The user whose sign-in name matches exactly. `-eq` means "equals" |
| 2 | Users in IT whose accounts are enabled. `-and` requires both conditions, and `$true` means yes |
| 3 | Accounts created on or after December 1, 2026. `-ge` means "greater than or equal to," which for dates is "on or after" |

See the [full list of operators](Syntax-Reference#operators).

> **Note:** A misspelled property name in a filter can return no results instead of an error. Verify the spelling before concluding that no match exists.

### Use a variable in a filter

```powershell
$dept = 'IT'
Get-ADUser -Filter "Department -eq '$dept'"
```

Line 1 stores `IT` in a variable named `dept`. Line 2 encloses the condition in **double** quotation marks, so PowerShell replaces `$dept` with `IT` before the search runs. The value itself is then enclosed in single quotation marks.

## Limit the search to one OU

```powershell
Get-ADUser -Filter * -SearchBase 'OU=Staff,DC=example,DC=com' -SearchScope OneLevel
```

| Part | Meaning |
|---|---|
| `-Filter *` | All users. `Get-ADUser` requires either `-Filter` or `-Identity`, even when no condition is needed |
| `-SearchBase` | The [DN](Active-Directory-Basics#distinguished-names) of the OU where the search begins |
| `-SearchScope` | How far the search extends below that OU |

| `-SearchScope` value | Searches |
|---|---|
| `Subtree` | The OU and every OU inside it. This is the default |
| `OneLevel` | Only objects directly inside the OU |
| `Base` | Only the object named in `-SearchBase` |

## Find accounts by status

`Search-ADAccount` has a switch for each common account condition:

```powershell
Search-ADAccount -LockedOut
Search-ADAccount -AccountDisabled -UsersOnly
Search-ADAccount -PasswordExpired
Search-ADAccount -AccountExpiring -TimeSpan 14.00:00:00
Search-ADAccount -AccountInactive -TimeSpan 90.00:00:00 -UsersOnly
```

| Parameter | Finds |
|---|---|
| `-LockedOut` | Accounts locked by too many failed sign-in attempts |
| `-AccountDisabled` | Accounts turned off by an administrator |
| `-PasswordExpired` | Accounts whose password is past its maximum age |
| `-AccountExpiring` | Accounts that will reach their expiration date within the time span |
| `-AccountInactive` | Accounts with no recorded sign-in during the time span |
| `-TimeSpan 14.00:00:00` | Sets the time span, here 14 days. The format is `days.hours:minutes:seconds` |
| `-UsersOnly` | Excludes computers. `-ComputersOnly` does the opposite |

> **Note:** Inactivity results are approximate. To reduce network traffic, AD updates the shared last sign-in date only when the stored value is roughly 9 to 14 days old. A 90-day search is reliable; a 7-day search is not.

## Export the results

```powershell
Get-ADUser -Filter 'Department -eq "IT"' -Properties Title |
    Select-Object -Property Name, SamAccountName, Title |
    Export-Csv -Path .\it-staff.csv -NoTypeInformation
```

| Line | Meaning |
|---|---|
| 1 | Finds all users in IT and retrieves their title. A line ending in `\|` continues on the next line |
| 2 | Keeps three properties, which become the columns |
| 3 | `Export-Csv` saves the result as a spreadsheet. `-Path` sets the file name, and `.\` means the current folder |

`-NoTypeInformation` omits a technical header line that Windows PowerShell 5.1 would otherwise add to the file.

## Count the results

```powershell
(Get-ADUser -Filter * | Measure-Object).Count
```

`Measure-Object` counts the objects it receives, and `.Count` returns only the number.

Next: [Making changes safely](Making-Changes-Safely)

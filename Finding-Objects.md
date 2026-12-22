Nothing on this page changes AD, so it's a good place to experiment. The examples use `Get-ADUser`, but `Get-ADGroup` and `Get-ADComputer` work the same way.

```mermaid
flowchart LR
    Q{"What do you know?"}
    Q -- "The username" --> I["Get-ADUser jsmith"]
    Q -- "Something else<br/>name, department..." --> F["Get-ADUser -Filter"]
    Q -- "A problem<br/>locked, expired, inactive" --> S["Search-ADAccount"]
```

## You know the username

```powershell
Get-ADUser jsmith
```

This also accepts a DN, SID or GUID. It does **not** accept a full name or an email address. For those, use a filter.

## You know something else

```powershell
Get-ADUser -Filter 'Name -like "*Smith*"'
Get-ADUser -Filter 'UserPrincipalName -eq "jsmith@example.com"'
Get-ADUser -Filter 'Department -eq "IT" -and Enabled -eq $true'
```

| Operator | Means |
|---|---|
| `-eq`, `-ne` | Is, is not |
| `-like`, `-notlike` | Matches a `*` pattern, or doesn't |
| `-gt`, `-lt` | After or before, for dates; more or less, for numbers |
| `-and`, `-or`, `-not` | Combine or reverse conditions |

To use a variable, switch the quotes around:

```powershell
$dept = 'IT'
Get-ADUser -Filter "Department -eq '$dept'"
```

> ⚠️ **No results doesn't always mean no match.** A misspelled property name in a filter can return nothing instead of an error. Check the spelling before you trust an empty result.

## You're looking for a problem

```powershell
Search-ADAccount -LockedOut
Search-ADAccount -AccountDisabled -UsersOnly
Search-ADAccount -PasswordExpired
Search-ADAccount -AccountExpiring -TimeSpan 14.00:00:00            # in the next 14 days
Search-ADAccount -AccountInactive -TimeSpan 90.00:00:00 -UsersOnly # no sign-in for 90 days
```

`-TimeSpan` is written as `days.hours:minutes:seconds`.

> ⚠️ **"Inactive" is approximate.** AD can be up to about two weeks behind on last sign-in dates, by design. That's fine for finding accounts unused for 90 days, and useless for "did they sign in yesterday?"

## Show more details

By default you get about ten properties. Ask for others with `-Properties`:

```powershell
Get-ADUser jsmith -Properties Title, Department, LastLogonDate
```

`-Properties` **fetches** and `Select-Object` **displays**. If a column is blank when you know it has a value, you probably forgot to fetch it:

```powershell
Get-ADUser jsmith -Properties Title | Select-Object Name, Title
```

See [User properties](User-Properties) for the names.

## What does `*` mean?

It depends on where it is.

| Written as | Means |
|---|---|
| `-Filter *` | Every object |
| `-Properties *` | Every property. Good for exploring one object, slow for thousands |
| `"Smith*"` | Starts with Smith |
| `"*Smith"` | Ends with Smith |
| `"*Smith*"` | Contains Smith |

Inside a filter, `*` only works with `-like`. With `-eq` it looks for a literal asterisk.

## Search one OU

```powershell
Get-ADUser -Filter * -SearchBase 'OU=Staff,DC=example,DC=com'
```

This includes any OUs inside it. Add `-SearchScope OneLevel` to leave those out.

## Save the results

```powershell
Get-ADUser -Filter 'Department -eq "IT"' -Properties Title |
    Select-Object Name, SamAccountName, Title |
    Export-Csv .\it-staff.csv -NoTypeInformation
```

For a quick look, end with `Format-Table` instead. To just count, wrap it: `(Get-ADUser -Filter *).Count`.

Next: [Making changes safely](Making-Changes-Safely)

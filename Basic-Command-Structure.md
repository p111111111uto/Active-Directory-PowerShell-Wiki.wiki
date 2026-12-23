PowerShell commands, called **cmdlets** (pronounced "command-lets"), share one structure:

```powershell
Get-ADUser -Identity jsmith -Properties Title, Department
```

| Part | Type | Meaning |
|---|---|---|
| `Get-ADUser` | Cmdlet | The action to perform: retrieve an AD user |
| `-Identity` | Parameter | A named setting. This one specifies which object to use |
| `jsmith` | Value | The value given to `-Identity` |
| `-Properties` | Parameter | Requests additional properties beyond the default set |
| `Title, Department` | Values | Commas separate multiple values for the same parameter |

PowerShell ignores uppercase and lowercase in commands, so `get-aduser` also works.

## Result

```text
Department        : IT
DistinguishedName : CN=Jane Smith,OU=Staff,DC=example,DC=com
Enabled           : True
GivenName         : Jane
Name              : Jane Smith
ObjectClass       : user
ObjectGUID        : 3f2b8c1e-5d47-4a90-9c36-7be1f0a2d458
SamAccountName    : jsmith
SID               : S-1-5-21-1004336348-1177238915-682003330-1104
Surname           : Smith
Title             : Systems Administrator
UserPrincipalName : jsmith@example.com
```

The property name is on the left and its value is on the right. The result is an **object**, not plain text, which is why other commands can sort, filter or change it. [User properties](User-Properties) explains each name.

## Verbs

Cmdlet names follow the pattern **Verb-Noun**. The verb shows whether a command only reads or also makes changes.

| Verb | Action | Changes AD? |
|---|---|---|
| `Get` | Retrieves objects | No |
| `Search` | Finds accounts by status, such as locked or expired | No |
| `New` | Creates an object | Yes |
| `Set` | Modifies an existing object | Yes |
| `Add` | Adds members to a group | Yes |
| `Remove` | Removes group members, or deletes an object | Yes |
| `Enable`, `Disable` | Allows or prevents use of an account | Yes |
| `Unlock` | Clears an account lockout | Yes |
| `Move` | Moves an object to another OU | Yes |
| `Rename` | Changes the name of an object | Yes |
| `Restore` | Recovers a deleted object | Yes |

## Types of parameters

| Type | Example | Explanation |
|---|---|---|
| Takes a value | `-Title 'Team Lead'` | The value follows the parameter |
| Takes true or false | `-Enabled $true` | `$true` and `$false` are PowerShell's built-in yes and no values |
| Switch | `-Reset` | Takes no value. Including it turns the option on |

## The -Identity parameter

`-Identity` selects one object. For users, groups and computers it accepts any of the following:

| Accepted value | Example |
|---|---|
| SamAccountName | `jsmith` |
| Distinguished name | `'CN=Jane Smith,OU=Staff,DC=example,DC=com'` |
| SID | `S-1-5-21-...-1104` |
| GUID | `3f2b8c1e-...` |

It does **not** accept a full name, such as `'Jane Smith'`, or an email address. Use [`-Filter`](Finding-Objects#search-with-a-filter) for those.

> **Note:** `-Identity` is a positional parameter, so its name can be omitted. `Get-ADUser jsmith` and `Get-ADUser -Identity jsmith` are the same command. This wiki includes the name for clarity.

## The pipeline

The `|` symbol, called a pipe, sends the result of one command to the next. Read it as "then":

```powershell
Get-ADUser -Identity jsmith | Select-Object -Property Name, Enabled
```

This retrieves the user, *then* keeps only the properties listed after `-Property`. `Select-Object` affects only what is displayed. It does not change AD.

## Splatting

Commands with many parameters become difficult to read on one line. **Splatting** stores the parameters in a list first:

```powershell
$changes = @{
    Identity   = 'jsmith'
    Title      = 'Systems Administrator'
    Department = 'IT'
}
Set-ADUser @changes
```

| Part | Meaning |
|---|---|
| `$changes =` | Creates a variable named `changes`. The name is your choice |
| `@{ }` | A hashtable: a list of names, each paired with a value |
| `Title = 'Systems Administrator'` | Equivalent to `-Title 'Systems Administrator'`. `Department` works the same way as `-Department`. The dash is omitted inside the list |
| `Set-ADUser` | Modifies an existing user |
| `@changes` | Passes every entry in the list as a parameter. Note the `@` in place of `$` |

The same command on one line:

```powershell
Set-ADUser -Identity jsmith -Title 'Systems Administrator' -Department 'IT'
```

## Built-in help

```powershell
Get-Command -Module ActiveDirectory -Name *Group*
Get-Command -Name Set-ADUser -Syntax
Get-Help -Name Set-ADUser -Examples
Get-Help -Name Set-ADUser -Parameter Title
```

| Line | Purpose |
|---|---|
| 1 | `Get-Command` lists commands. `-Module` limits the list to the AD module, and `-Name *Group*` to names containing "Group" |
| 2 | `-Syntax` shows every parameter that the command accepts |
| 3 | `Get-Help` displays documentation, and `-Examples` shows Microsoft's usage examples |
| 4 | `-Parameter` describes one specific parameter, here `Title` |

If the help is incomplete, run `Update-Help -Module ActiveDirectory` once in PowerShell opened as administrator. This downloads the full help files.

Next: [Your environment](Your-Environment)

PowerShell has no undo function, and most changes take effect immediately. The four steps below apply to every change described in this wiki.

```mermaid
flowchart LR
    A["1. Review<br/>Get-ADUser"] --> B["2. Preview<br/>-WhatIf"] --> C["3. Run"] --> D["4. Verify<br/>Get-ADUser"]
```

## The process

This example disables an account.

**1. Review the object.** Confirm that it is the correct one, since names can be similar. `Get-ADUser` retrieves the user, `-Identity` selects it by username, and `-Properties` adds details that help to identify the person.

```powershell
Get-ADUser -Identity jsmith -Properties Title, Department
```

**2. Preview the change** by adding `-WhatIf`. `Disable-ADAccount` prevents an account from signing in.

```powershell
Disable-ADAccount -Identity jsmith -WhatIf
```

```text
What if: Performing the operation "Set" on target "CN=Jane Smith,OU=Staff,DC=example,DC=com".
```

| Part of the message | Meaning |
|---|---|
| `What if:` | This is a preview. Nothing has changed |
| `operation "Set"` | The type of action. Disabling an account modifies it, so the operation is "Set" |
| `target "CN=..."` | The object that would be affected. Check this carefully |

**3. Run the command** without `-WhatIf`.

```powershell
Disable-ADAccount -Identity jsmith
```

Most commands that make changes display nothing when they succeed.

**4. Verify the result.**

```powershell
Get-ADUser -Identity jsmith | Select-Object -Property Name, Enabled
```

`Select-Object -Property` displays only the listed properties. `Enabled` should now be `False`.

## -WhatIf and -Confirm

| Parameter | Behavior | Does AD change? |
|---|---|---|
| `-WhatIf` | Displays the intended action | No |
| `-Confirm` | Asks for approval before acting | Only if approved |
| `-Confirm:$false` | Suppresses the confirmation prompt | Yes, immediately |

Commands that begin with `Remove-` request confirmation by default. `-Confirm:$false` is common in scripts, where nobody is present to answer. Avoid it when working interactively.

The confirmation prompt offers these choices:

| Key | Effect |
|---|---|
| `Y` | Approves this action |
| `A` | Approves this and all remaining actions |
| `N` | Skips this action |
| `L` | Skips this and all remaining actions |

> **Note:** `-WhatIf` confirms which object would be affected. It does not guarantee success. Problems such as missing permissions or a rejected password may appear only when the command runs.

## Change several objects

Review the list of objects before connecting it to a command that makes changes:

```powershell
$users = Get-ADUser -Filter 'Department -eq "Temporary Staff"'
$users | Select-Object -Property Name, SamAccountName
$users | Disable-ADAccount -WhatIf
$users | Disable-ADAccount
```

| Line | Purpose |
|---|---|
| 1 | Finds the users with `-Filter`, which sets a condition: here, the department equals (`-eq`) "Temporary Staff". Stores them in the variable `$users`. Nothing is displayed |
| 2 | Displays the list for review |
| 3 | Previews the change for each user |
| 4 | Makes the change |

Storing the list ensures that line 4 affects the same users that were reviewed in line 2. Run the lines one at a time.

## Record the original values

```powershell
Get-ADUser -Identity jsmith -Properties * | Export-Clixml -Path .\jsmith-before.xml
Import-Clixml -Path .\jsmith-before.xml
```

Line 1 retrieves every property (`*`) and saves it with `Export-Clixml`. Line 2 reads the file back later with `Import-Clixml`. `-Path` is the file location, and `.\` means the current folder.

The file is a record, not a backup: it shows the previous values but cannot restore a deleted account. It contains personal information, so store it securely.

## Account for replication

A change is made on one domain controller and then copied to the others. Until that finishes, another domain controller may still return the old value. Use `-Server` to make and verify a change in the same place:

```powershell
Set-ADUser -Identity jsmith -Title 'Team Lead' -Server DC01
Get-ADUser -Identity jsmith -Properties Title -Server DC01
```

`Set-ADUser` modifies the user, `-Title` is the new job title, and `-Server DC01` sends each command to the domain controller named `DC01`. Without `-Server`, PowerShell selects one automatically.

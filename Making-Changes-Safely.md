PowerShell has no undo button. These four steps apply to every change in this wiki, so the other pages won't repeat them.

```mermaid
flowchart LR
    A["1. Look<br/>Get-ADUser"] --> B["2. Preview<br/>-WhatIf"] --> C["3. Run it"] --> D["4. Check<br/>Get-ADUser"]
```

**1. Look** at the object. Is this the right Jane Smith?

```powershell
Get-ADUser jsmith -Properties Title, Department
```

**2. Preview** by adding `-WhatIf`. Nothing changes.

```powershell
Disable-ADAccount jsmith -WhatIf
```
```text
What if: Performing the operation "Set" on target "CN=Jane Smith,OU=Staff,DC=example,DC=com".
```

**3. Run it** without `-WhatIf`.

```powershell
Disable-ADAccount jsmith
```

**4. Check** the result.

```powershell
Get-ADUser jsmith | Select-Object Name, Enabled
```

> 💡 `-WhatIf` shows **which object** you're about to touch. It doesn't promise the command will work, since a permission or password problem may only appear when you run it for real.

## Being asked first

`-Confirm` makes a command stop and ask. The `Remove-` commands do that already. You'll see `-Confirm:$false` in scripts online, which turns the question off. Leave it out until you're sure of the command.

## Changing many objects at once

Run the search by itself, read the list, and only then connect it to a change:

```powershell
# 1. Who would this affect?
$users = Get-ADUser -Filter 'Department -eq "Temp Staff"'
$users | Select-Object Name, SamAccountName
$users.Count

# 2. Preview
$users | Disable-ADAccount -WhatIf

# 3. Do it
$users | Disable-ADAccount
```

Saving the list in `$users` means step 3 acts on the same people you checked in step 1.

## Keep a copy of the old values

Before editing or deleting something, save what it looked like:

```powershell
Get-ADUser jsmith -Properties * | Export-Clixml .\jsmith-before.xml
```

It's a record to read from and won't restore the account for you. It does contain personal details, so store it somewhere private and delete it when you're done.

## The change isn't showing up

Another domain controller may not have the update yet. Use `-Server` to make the change and check it in the same place:

```powershell
Set-ADUser jsmith -Title 'Team Lead' -Server DC01
Get-ADUser jsmith -Properties Title -Server DC01
```

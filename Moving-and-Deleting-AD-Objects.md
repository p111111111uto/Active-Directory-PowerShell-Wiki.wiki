**On this page:** [Move](#move-something) · [Disable or delete?](#disable-or-delete) · [Delete](#delete-something) · [Restore](#restore-something-you-deleted)

## Move something

Look up the object, then send it to its new OU:

```powershell
Get-ADUser jsmith | Move-ADObject -TargetPath 'OU=Sales,DC=example,DC=com'
```

For other types, change the first part to `Get-ADComputer PC-012` or `Get-ADGroup 'App-Users'`. OUs have [an extra step](Organizational-Unit-Administration#move-an-ou).

| Stays the same | Can change |
|---|---|
| Password, username, group memberships | DN |
| Access that comes from groups | Group Policy settings |
| SID and GUID | Who is allowed to manage it |

## Disable or delete?

```mermaid
flowchart LR
    A["✅ Active"] -- "Disable-ADAccount" --> B["⏸️ Disabled<br/>keeps everything"]
    B -- "Enable-ADAccount" --> A
    B -- "Remove-ADUser" --> C["🗑️ Deleted"]
    C -- "Restore-ADObject<br/>only if the Recycle Bin was on" --> B
```

Disable when you can. It stops sign-ins and you can reverse it in seconds. Many organizations disable an account, move it to a "Disabled" OU, and delete it after a set time. Ask what your waiting period is, since there may be legal or records rules behind it.

## Delete something

```powershell
Remove-ADUser jsmith
Remove-ADGroup 'App-Users'
Remove-ADComputer PC-012
```

PowerShell asks you to confirm each one. Before answering yes, check whether the Recycle Bin is on (next section), because that decides whether you can get it back.

Have a look at the notes on [groups](Group-Administration-and-Membership#delete-a-group), [computers](Computer-Account-Administration#delete) and [OUs](Organizational-Unit-Administration#delete-an-ou) as well. Each has its own catch.

## Restore something you deleted

This depends on the **AD Recycle Bin**, which is off until someone turns it on. Check:

```powershell
Get-ADOptionalFeature -Filter 'Name -like "Recycle*"' | Select-Object Name, EnabledScopes
```

If `EnabledScopes` has a value, it's on. Find the object:

```powershell
$find = @{
    Filter                = 'SamAccountName -eq "jsmith"'
    IncludeDeletedObjects = $true
    Properties            = 'LastKnownParent', 'whenChanged'
}
$deleted = Get-ADObject @find
$deleted | Format-List Name, LastKnownParent, whenChanged
```

If that shows the right object, and only that one, bring it back:

```powershell
$deleted | Restore-ADObject
```

It returns to its old OU with its groups and permissions. If that OU was deleted too, restore the OU first, or pick another place with `-TargetPath`.

- Objects are usually kept for 180 days. Your organization may have changed that.
- Only things deleted **after** the Recycle Bin was turned on can be restored this way.
- Viewing and restoring deleted objects normally takes high-level admin rights.
- Turning the Recycle Bin on is permanent and affects the whole forest, so that decision belongs to whoever runs your AD.

If it's off, tell your AD administrators right away. They may be able to recover from a backup. Creating a new account with the same name won't bring the old access back.

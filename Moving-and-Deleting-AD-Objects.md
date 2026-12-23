**On this page:** [Move](#move-an-object) | [Disable or delete](#disable-or-delete) | [Delete](#delete-an-object) | [Restore](#restore-a-deleted-object)

## Move an object

```powershell
Get-ADUser -Identity jsmith | Move-ADObject -TargetPath 'OU=Sales,DC=example,DC=com'
```

| Part | Meaning |
|---|---|
| `Get-ADUser -Identity jsmith` | Finds the user |
| `\|` | Passes the user to the next command |
| `Move-ADObject` | Moves an object of any type to another OU in the domain |
| `-TargetPath` | The [DN](Active-Directory-Basics#distinguished-names) of the destination OU |

`Move-ADObject` works with every object type, including types that have no username, such as OUs. For that reason its `-Identity` parameter accepts only a DN or GUID. Finding the object with `Get-ADUser` first avoids typing the DN.

To move another type of object, replace the first command:

| Object | First command |
|---|---|
| Computer | `Get-ADComputer -Identity PC-012` |
| Group | `Get-ADGroup -Identity 'App-Users'` |
| OU | See [Move an OU](Organizational-Unit-Administration#move-an-ou). The deletion protection must be turned off first |

### Effects of a move

| Remains the same | May change |
|---|---|
| Username and password | Distinguished name |
| Group memberships, and the access they provide | Group Policy settings |
| SID and GUID | Which administrators can manage the object |

## Disable or delete

```mermaid
flowchart LR
    A["✅ Active"] -- "Disable-ADAccount" --> B["⏸️ Disabled<br/>All data retained"]
    B -- "Enable-ADAccount" --> A
    B -- "Remove-ADUser" --> C["🗑️ Deleted"]
    C -- "Restore-ADObject<br/>Requires Recycle Bin" --> B
```

| | Disable | Delete |
|---|---|---|
| Can the user sign in? | No | No |
| Are group memberships kept? | Yes | Only if the object is restored from the Recycle Bin |
| Can it be reversed? | Yes, immediately | Only under certain conditions |

Disabling is the safer choice. Many organizations disable an account, move it to a dedicated OU, and delete it after a retention period. That period may be a legal or records requirement, so confirm it before deleting anything.

## Delete an object

Before deleting, check whether the [Recycle Bin](#restore-a-deleted-object) is enabled, because it determines whether the object can be recovered.

```powershell
Remove-ADUser -Identity jsmith
Remove-ADGroup -Identity 'App-Users'
Remove-ADComputer -Identity PC-012
```

Each command deletes the object given in `-Identity`, after asking for confirmation. Some object types have additional considerations:

| Object | Command | Consideration |
|---|---|---|
| User | `Remove-ADUser` | A new account with the same name does not regain the previous access |
| Group | `Remove-ADGroup` | [Members lose the access that it provided](Group-Administration-and-Membership#delete-a-group) |
| Computer | `Remove-ADComputer` | [BitLocker keys may be stored beneath it](Computer-Account-Administration#delete-a-computer) |
| OU | `Remove-ADOrganizationalUnit` | [It must be empty and unprotected](Organizational-Unit-Administration#delete-an-ou) |

## Restore a deleted object

The **AD Recycle Bin** retains deleted objects with their properties and group memberships. It is off by default, and it can restore only objects that were deleted after it was turned on.

**1. Check whether it is enabled.**

```powershell
Get-ADOptionalFeature -Filter 'Name -like "Recycle*"' | Select-Object -Property Name, EnabledScopes
```

`Get-ADOptionalFeature` lists AD features that are turned on separately, and `-Filter` limits the list to names that match (`-like`) "Recycle" followed by anything. `Select-Object` displays two properties. `EnabledScopes` shows where the feature is active, and an empty value means that it is off.

**2. Find the deleted object.**

```powershell
$search = @{
    Filter                = 'SamAccountName -eq "jsmith"'
    IncludeDeletedObjects = $true
    Properties            = 'LastKnownParent', 'whenChanged'
}
$deleted = Get-ADObject @search
$deleted | Format-List -Property Name, LastKnownParent, whenChanged
```

| Part | Meaning |
|---|---|
| `$search = @{ }` | A list of parameters, passed with `@search`. See [splatting](Basic-Command-Structure#splatting) |
| `Filter` | Matches the username (`-eq` means "equals") of the deleted account |
| `IncludeDeletedObjects` | Includes deleted objects, which are otherwise hidden. It is a switch, so `$true` turns it on |
| `Properties` | Requests the two properties below |
| `LastKnownParent` | The OU that contained the object |
| `whenChanged` | The last change, which is normally the deletion |
| `$deleted = Get-ADObject` | Stores the result. `Get-ADObject` is required because `Get-ADUser` cannot return deleted objects |
| `Format-List -Property` | Displays the listed properties, one per line |

**3. Confirm that exactly one object is listed and that it is the correct one, then restore it.**

```powershell
$deleted | Restore-ADObject
```

`Restore-ADObject` returns the object to its last OU. If that OU was also deleted, restore the OU first, or add `-TargetPath` with the DN of another OU.

### Limitations

| Topic | Detail |
|---|---|
| Retention | Usually 180 days. Older forests may use 60 days, and the value can be changed |
| Permissions | Viewing and restoring deleted objects normally requires high-level administrative rights |
| Enabling the Recycle Bin | Permanent, and applies to the entire forest. The decision belongs to the administrators responsible for the forest |
| When it is off | Contact the AD administrators promptly. Recovery from a backup may still be possible |

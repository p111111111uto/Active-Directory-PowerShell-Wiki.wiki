This page covers common read-only Active Directory group commands.

## Get Information About a Group

```powershell
Get-ADGroup -Identity "<group-name>"
```

Example:

```powershell
Get-ADGroup -Identity "Example Security Group"
```

## View Common Group Properties

```powershell
Get-ADGroup -Identity "<group-name>" -Properties `
    Description, GroupCategory, GroupScope, ManagedBy, WhenCreated |
    Select-Object Name, SamAccountName, Description, GroupCategory,
    GroupScope, ManagedBy, WhenCreated, DistinguishedName
```

## Common Group Properties

| Property | Meaning |
|---|---|
| `Name` | Group name |
| `SamAccountName` | Logon-compatible name for the group |
| `Description` | Group description |
| `GroupCategory` | Whether the group is a `Security` or `Distribution` group |
| `GroupScope` | `DomainLocal`, `Global`, or `Universal` |
| `ManagedBy` | Account designated as the group manager |
| `WhenCreated` | Date the group was created |
| `DistinguishedName` | Full AD path for the group |

## Find Groups by Name

```powershell
Get-ADGroup -Filter 'Name -like "*VPN*"'
```

This finds groups with `VPN` anywhere in the group name.

## Find Security Groups

```powershell
Get-ADGroup -Filter 'GroupCategory -eq "Security"'
```

## List Direct Group Members

```powershell
Get-ADGroupMember -Identity "<group-name>"
```

## Display Useful Member Details

```powershell
Get-ADGroupMember -Identity "<group-name>" |
    Select-Object Name, SamAccountName, ObjectClass
```

`ObjectClass` identifies the type of object, such as `user`, `group`, `computer`, or `contact`.

## List Nested Group Members

```powershell
Get-ADGroupMember -Identity "<group-name>" -Recursive
```

The `-Recursive` parameter follows nested groups and returns their members as well.

## List a User's Group Memberships

```powershell
Get-ADPrincipalGroupMembership -Identity <username> |
    Select-Object Name, GroupScope, GroupCategory
```

This command lists the groups associated with the specified user account.
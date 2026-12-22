This page covers common commands for creating and managing Active Directory groups and group memberships.

Groups are commonly used to organize access, mailing lists, administrative roles, or other directory functions.

## Important Group Terms

| Term | Meaning |
|---|---|
| Security group | A group that can commonly be used to assign access or permissions. |
| Distribution group | A group commonly used for email distribution and not for access control. |
| Group scope | Controls where and how the group can be used in an AD environment. |
| Global group | Typically used to organize accounts from the same domain. |
| Domain Local group | Typically used to assign access to resources in a domain. |
| Universal group | Can be used across domains in a forest, subject to the environment's design. |
| Nested group | A group that is a member of another group. |

## Create a Group with `New-ADGroup`

```powershell
New-ADGroup `
    -Name "Example Application Users" `
    -SamAccountName "ExampleAppUsers" `
    -GroupCategory Security `
    -GroupScope Global `
    -Path "OU=Groups,DC=example,DC=gov" `
    -Description "Authorized users of the Example Application"
```

### What Each Part Means

| Parameter | Purpose |
|---|---|
| `-Name` | Sets the group name shown in Active Directory. |
| `-SamAccountName` | Sets the group's logon-compatible name. |
| `-GroupCategory Security` | Creates a security group. |
| `-GroupScope Global` | Sets the group's scope. Confirm the appropriate scope under local group-design standards. |
| `-Path` | Specifies the OU where the group object will be created. |
| `-Description` | Adds a human-readable purpose for the group. |

Preview the action first:

```powershell
New-ADGroup `
    -Name "Example Application Users" `
    -SamAccountName "ExampleAppUsers" `
    -GroupCategory Security `
    -GroupScope Global `
    -Path "OU=Groups,DC=example,DC=gov" `
    -WhatIf
```

## View Group Details Before Changing It

```powershell
Get-ADGroup -Identity "<group-name>" -Properties `
    Description, GroupCategory, GroupScope, ManagedBy, DistinguishedName |
    Select-Object Name, SamAccountName, Description, GroupCategory,
    GroupScope, ManagedBy, DistinguishedName
```

## Change Group Properties with `Set-ADGroup`

Change a description:

```powershell
Set-ADGroup `
    -Identity "<group-name>" `
    -Description "Updated group purpose or ownership information"
```

Set a manager or group owner:

```powershell
Set-ADGroup `
    -Identity "<group-name>" `
    -ManagedBy <manager-username>
```

`-ManagedBy` identifies the account designated as responsible for the group. It does not automatically grant the manager permissions to change membership.

## Add a User to a Group

```powershell
Add-ADGroupMember -Identity "<group-name>" -Members <username>
```

### What Each Part Means

| Parameter | Purpose |
|---|---|
| `-Identity` | Identifies the group being modified. |
| `-Members` | Identifies the user, group, computer, or other permitted AD object to add. |

Preview before adding membership:

```powershell
Add-ADGroupMember `
    -Identity "<group-name>" `
    -Members <username> `
    -WhatIf
```

Verify membership afterward:

```powershell
Get-ADGroupMember -Identity "<group-name>" |
    Select-Object Name, SamAccountName, ObjectClass
```

## Add Multiple Users to a Group

```powershell
Add-ADGroupMember `
    -Identity "<group-name>" `
    -Members user1, user2, user3
```

Each value after `-Members` identifies an object to add.

Before adding multiple members, verify each intended account and use `-WhatIf` to preview the change.

```powershell
Add-ADGroupMember `
    -Identity "<group-name>" `
    -Members user1, user2, user3 `
    -WhatIf
```

## Remove a User from a Group

```powershell
Remove-ADGroupMember `
    -Identity "<group-name>" `
    -Members <username> `
    -Confirm
```

This removes the specified account from the group. It does not delete the user account.

Preview the removal first:

```powershell
Remove-ADGroupMember `
    -Identity "<group-name>" `
    -Members <username> `
    -WhatIf
```

## View a User's Group Memberships

```powershell
Get-ADPrincipalGroupMembership -Identity <username> |
    Select-Object Name, GroupScope, GroupCategory
```

This displays groups associated with the user.

## View a Group's Direct Members

```powershell
Get-ADGroupMember -Identity "<group-name>" |
    Select-Object Name, SamAccountName, ObjectClass
```

## View Nested Members

```powershell
Get-ADGroupMember -Identity "<group-name>" -Recursive |
    Select-Object Name, SamAccountName, ObjectClass
```

`-Recursive` follows nested groups. This is helpful for reviewing effective membership but can return more objects than direct membership alone.

## Remove a Group

```powershell
Remove-ADGroup -Identity "<group-name>" -Confirm
```

Preview deletion first:

```powershell
Remove-ADGroup -Identity "<group-name>" -WhatIf
```

Deleting a group does not automatically delete its members, but it can affect access and business processes. Follow approved change-management procedures before removal.

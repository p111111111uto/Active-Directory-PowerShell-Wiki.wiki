This page explains how to move and remove Active Directory objects.

These actions can affect user access, group policy, delegated administration, scripts, applications, and records-management requirements. Always verify the object, preview the command, and follow approved change procedures.

## Moving Objects with `Move-ADObject`

`Move-ADObject` moves an existing Active Directory object to another OU or container.

The command requires:

- `-Identity`: The Distinguished Name of the object to move.
- `-TargetPath`: The Distinguished Name of the destination OU or container.

## Move a User

```powershell
Move-ADObject `
    -Identity "CN=Jane Smith,OU=Users,DC=example,DC=gov" `
    -TargetPath "OU=NewDepartment,DC=example,DC=gov" `
    -Confirm
```

Preview first:

```powershell
Move-ADObject `
    -Identity "CN=Jane Smith,OU=Users,DC=example,DC=gov" `
    -TargetPath "OU=NewDepartment,DC=example,DC=gov" `
    -WhatIf
```

## Move a Computer

```powershell
Move-ADObject `
    -Identity "CN=PC-12345,OU=Workstations,DC=example,DC=gov" `
    -TargetPath "OU=RetiredDevices,DC=example,DC=gov" `
    -Confirm
```

## Move a Group

```powershell
Move-ADObject `
    -Identity "CN=Example Application Users,OU=Groups,DC=example,DC=gov" `
    -TargetPath "OU=ArchivedGroups,DC=example,DC=gov" `
    -Confirm
```

## Find an Object's Distinguished Name

Find a user Distinguished Name:

```powershell
Get-ADUser -Identity <username> -Properties DistinguishedName |
    Select-Object Name, DistinguishedName
```

Find a computer Distinguished Name:

```powershell
Get-ADComputer -Identity "<computer-name>" -Properties DistinguishedName |
    Select-Object Name, DistinguishedName
```

Find a group Distinguished Name:

```powershell
Get-ADGroup -Identity "<group-name>" -Properties DistinguishedName |
    Select-Object Name, DistinguishedName
```

## Verify an Object's Location After Moving It

```powershell
Get-ADUser -Identity <username> -Properties DistinguishedName |
    Select-Object Name, SamAccountName, DistinguishedName
```

## Removing Objects

Removing an AD object deletes the object from Active Directory. It is different from disabling an account.

| Action | Result |
|---|---|
| Disable an account | The object remains in AD, but the account cannot sign in. |
| Remove an object | The object is deleted from AD. |

## Remove a User

```powershell
Remove-ADUser -Identity <username> -Confirm
```

Preview first:

```powershell
Remove-ADUser -Identity <username> -WhatIf
```

## Remove a Group

```powershell
Remove-ADGroup -Identity "<group-name>" -Confirm
```

Preview first:

```powershell
Remove-ADGroup -Identity "<group-name>" -WhatIf
```

## Remove a Computer

```powershell
Remove-ADComputer -Identity "<computer-name>" -Confirm
```

Preview first:

```powershell
Remove-ADComputer -Identity "<computer-name>" -WhatIf
```

## Remove an OU

```powershell
Remove-ADOrganizationalUnit `
    -Identity "OU=Example Department,DC=example,DC=gov" `
    -Confirm
```

Preview first:

```powershell
Remove-ADOrganizationalUnit `
    -Identity "OU=Example Department,DC=example,DC=gov" `
    -WhatIf
```

Before deleting any object, confirm:

1. The object is the correct one.
2. The object is no longer needed.
3. Required records, approvals, and retention requirements have been addressed.
4. The deletion will not interrupt authorized access, applications, or operational processes.
5. The object is not protected from accidental deletion, unless removal of that protection is approved and necessary.
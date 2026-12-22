This page covers commands for creating, updating, protecting, moving, and removing Active Directory Organizational Units, or OUs.

An OU is a container that can hold users, groups, computers, and other OUs.

## View Existing OUs

```powershell
Get-ADOrganizationalUnit -Filter * |
    Select-Object Name, DistinguishedName, ProtectedFromAccidentalDeletion
```

## Create an OU with `New-ADOrganizationalUnit`

```powershell
New-ADOrganizationalUnit `
    -Name "Example Department" `
    -Path "DC=example,DC=gov" `
    -ProtectedFromAccidentalDeletion $true `
    -Description "OU for Example Department objects"
```

### What Each Part Means

| Parameter | Purpose |
|---|---|
| `-Name` | Sets the OU name. |
| `-Path` | Specifies where the OU will be created. In this example, it is created directly under the domain. |
| `-ProtectedFromAccidentalDeletion $true` | Enables protection intended to reduce accidental deletion or movement. |
| `-Description` | Documents the purpose of the OU. |

Preview the command:

```powershell
New-ADOrganizationalUnit `
    -Name "Example Department" `
    -Path "DC=example,DC=gov" `
    -ProtectedFromAccidentalDeletion $true `
    -WhatIf
```

## Create a Child OU

```powershell
New-ADOrganizationalUnit `
    -Name "Users" `
    -Path "OU=Example Department,DC=example,DC=gov" `
    -ProtectedFromAccidentalDeletion $true
```

This creates an OU named `Users` inside the `Example Department` OU.

## Change an OU Description

```powershell
Set-ADOrganizationalUnit `
    -Identity "OU=Example Department,DC=example,DC=gov" `
    -Description "Updated purpose and ownership information"
```

`-Identity` identifies the existing OU by its Distinguished Name.

## View Accidental-Deletion Protection

```powershell
Get-ADOrganizationalUnit `
    -Identity "OU=Example Department,DC=example,DC=gov" `
    -Properties ProtectedFromAccidentalDeletion |
    Select-Object Name, DistinguishedName, ProtectedFromAccidentalDeletion
```

## Change Accidental-Deletion Protection

Enable protection:

```powershell
Set-ADOrganizationalUnit `
    -Identity "OU=Example Department,DC=example,DC=gov" `
    -ProtectedFromAccidentalDeletion $true
```

Disable protection:

```powershell
Set-ADOrganizationalUnit `
    -Identity "OU=Example Department,DC=example,DC=gov" `
    -ProtectedFromAccidentalDeletion $false
```

`$true` means enabled. `$false` means disabled.

Only disable deletion protection when authorized and when it is necessary for an approved administrative action.

## Move an OU

```powershell
Move-ADObject `
    -Identity "OU=Example Department,DC=example,DC=gov" `
    -TargetPath "OU=Headquarters,DC=example,DC=gov" `
    -Confirm
```

This moves the specified OU into the destination OU.

Preview first:

```powershell
Move-ADObject `
    -Identity "OU=Example Department,DC=example,DC=gov" `
    -TargetPath "OU=Headquarters,DC=example,DC=gov" `
    -WhatIf
```

Moving OUs can affect delegated administration, Group Policy application, scripts, and organizational processes. Confirm the impact before moving an OU.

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

An OU may need to be empty and may have accidental-deletion protection enabled. Follow approved procedures before attempting removal.
This page covers common commands for managing Active Directory computer objects.

A computer object represents a device joined to the domain. The computer object is separate from the physical device itself.

## View a Computer Before Making Changes

```powershell
Get-ADComputer -Identity "<computer-name>" -Properties `
    DNSHostName, Enabled, OperatingSystem, OperatingSystemVersion,
    Description, LastLogonDate, DistinguishedName |
    Select-Object Name, DNSHostName, Enabled, OperatingSystem,
    OperatingSystemVersion, Description, LastLogonDate, DistinguishedName
```

## Create a Computer Object with `New-ADComputer`

```powershell
New-ADComputer `
    -Name "PC-12345" `
    -SamAccountName "PC-12345$" `
    -Path "OU=Workstations,DC=example,DC=gov" `
    -Description "Example workstation computer account"
```

### What Each Part Means

| Parameter | Purpose |
|---|---|
| `-Name` | Sets the computer object's name in Active Directory. |
| `-SamAccountName` | Sets the computer account name. Computer account names commonly end with a dollar sign (`$`). |
| `-Path` | Specifies the OU where the computer object will be created. |
| `-Description` | Adds a description to help identify the computer object. |

Preview the command:

```powershell
New-ADComputer `
    -Name "PC-12345" `
    -SamAccountName "PC-12345$" `
    -Path "OU=Workstations,DC=example,DC=gov" `
    -WhatIf
```

## Change Computer Properties with `Set-ADComputer`

Change a computer description:

```powershell
Set-ADComputer `
    -Identity "<computer-name>" `
    -Description "Assigned to approved business function"
```

The `-Identity` value identifies the existing computer object that should be changed.

## Enable a Computer Account

```powershell
Enable-ADAccount -Identity "<computer-name>"
```

Preview first:

```powershell
Enable-ADAccount -Identity "<computer-name>" -WhatIf
```

Verify afterward:

```powershell
Get-ADComputer -Identity "<computer-name>" -Properties Enabled |
    Select-Object Name, Enabled
```

## Disable a Computer Account

```powershell
Disable-ADAccount -Identity "<computer-name>" -Confirm
```

This disables the computer's AD account. It does not erase the device or remove software from the device.

Preview first:

```powershell
Disable-ADAccount -Identity "<computer-name>" -WhatIf
```

## Move a Computer Object to Another OU

```powershell
Move-ADObject `
    -Identity "CN=PC-12345,OU=Workstations,DC=example,DC=gov" `
    -TargetPath "OU=RetiredDevices,DC=example,DC=gov" `
    -Confirm
```

### What Each Part Means

| Parameter | Purpose |
|---|---|
| `-Identity` | The Distinguished Name of the computer object being moved. |
| `-TargetPath` | The Distinguished Name of the destination OU. |
| `-Confirm` | Prompts for confirmation before moving the object. |

Verify the new location:

```powershell
Get-ADComputer -Identity "<computer-name>" -Properties DistinguishedName |
    Select-Object Name, DistinguishedName
```

## Remove a Computer Object

```powershell
Remove-ADComputer -Identity "<computer-name>" -Confirm
```

Preview deletion first:

```powershell
Remove-ADComputer -Identity "<computer-name>" -WhatIf
```

Removing the computer object can affect domain join status, access, and asset-management processes. Follow approved procedures before deletion.
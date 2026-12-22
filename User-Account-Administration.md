This page covers common commands for creating and managing Active Directory user accounts.

Use these commands only when you have the required delegated permissions and the action is authorized.

## Important Terms

| Term | Meaning |
|---|---|
| User object | The Active Directory object representing a user account. |
| `SamAccountName` | The traditional Windows username, such as `jsmith`. |
| `UserPrincipalName` | The sign-in name, often formatted like an email address, such as `jsmith@example.gov`. |
| Distinguished Name | The full AD location of an object, such as `CN=Jane Smith,OU=Users,DC=example,DC=gov`. |
| OU | Organizational Unit. A container used to organize AD objects. |
| Identity | A value that identifies the object PowerShell should work with. |

## Create a User with `New-ADUser`

`New-ADUser` creates a new user object in Active Directory.

```powershell
New-ADUser `
    -Name "Jane Smith" `
    -GivenName "Jane" `
    -Surname "Smith" `
    -DisplayName "Jane Smith" `
    -SamAccountName "jsmith" `
    -UserPrincipalName "jsmith@example.gov" `
    -Path "OU=Users,DC=example,DC=gov" `
    -Enabled $true `
    -AccountPassword (Read-Host -AsSecureString "Enter initial password")
```

### What Each Part Means

| Parameter | Purpose |
|---|---|
| `-Name` | Sets the name of the AD object. This is often the Common Name, or CN, of the object. |
| `-GivenName` | Sets the user's first name. |
| `-Surname` | Sets the user's last name. |
| `-DisplayName` | Sets the friendly name displayed in directories and address lists. |
| `-SamAccountName` | Sets the traditional username used in many Windows environments. |
| `-UserPrincipalName` | Sets the user's sign-in name, often in an email-like format. |
| `-Path` | Specifies the OU or container where the new user object will be created. |
| `-Enabled $true` | Creates the account in an enabled state. |
| `-AccountPassword` | Sets the account's initial password. |

### Why `Read-Host -AsSecureString` Is Used

```powershell
Read-Host -AsSecureString "Enter initial password"
```

This prompts the operator to enter a password without showing it as plain text in the console.

### Preview a New User Command

```powershell
New-ADUser `
    -Name "Jane Smith" `
    -SamAccountName "jsmith" `
    -Path "OU=Users,DC=example,DC=gov" `
    -WhatIf
```

## View an Existing User Before Making Changes

```powershell
Get-ADUser -Identity <username> -Properties `
    DisplayName, Department, Title, Manager, Enabled, DistinguishedName |
    Select-Object Name, SamAccountName, DisplayName, Department, Title,
    Manager, Enabled, DistinguishedName
```

Review the returned object before changing it.

## Change User Properties with `Set-ADUser`

`Set-ADUser` changes properties on an existing user object.

### Change a Title

```powershell
Set-ADUser -Identity <username> -Title "Systems Administrator"
```

### Change a Department

```powershell
Set-ADUser -Identity <username> -Department "Information Technology"
```

### Change Multiple Properties

```powershell
Set-ADUser `
    -Identity <username> `
    -Title "Systems Administrator" `
    -Department "Information Technology" `
    -Office "Headquarters"
```

`-Identity` identifies the user to modify. The other parameters describe the values to set on that user.

### Set a Description

```powershell
Set-ADUser `
    -Identity <username> `
    -Description "Updated through approved request <ticket-number>"
```

A clear description can help future administrators understand why an object was changed. Follow local requirements for ticket references and descriptions.

### Set an Account Expiration Date

```powershell
Set-ADUser `
    -Identity <username> `
    -AccountExpirationDate "12/31/2027"
```

This sets the date when the user account will expire.

### Clear an Account Expiration Date

```powershell
Set-ADUser -Identity <username> -AccountExpirationDate $null
```

`$null` means no value. In this case, it removes the configured expiration date.

## Enable a User Account

```powershell
Enable-ADAccount -Identity <username>
```

Use `Enable-ADAccount` when an existing AD account is disabled and has been approved for reactivation.

Preview first:

```powershell
Enable-ADAccount -Identity <username> -WhatIf
```

Verify afterward:

```powershell
Get-ADUser -Identity <username> -Properties Enabled |
    Select-Object Name, SamAccountName, Enabled
```

## Disable a User Account

```powershell
Disable-ADAccount -Identity <username> -Confirm
```

This disables the AD account. It does not delete the user object.

Preview first:

```powershell
Disable-ADAccount -Identity <username> -WhatIf
```

Verify afterward:

```powershell
Get-ADUser -Identity <username> -Properties Enabled |
    Select-Object Name, SamAccountName, Enabled
```

## Unlock a User Account

```powershell
Unlock-ADAccount -Identity <username>
```

This removes the account lockout condition. It does not reset the password, enable a disabled account, or change group memberships.

Check lockout status before and after:

```powershell
Get-ADUser -Identity <username> -Properties LockedOut |
    Select-Object Name, SamAccountName, LockedOut
```

## Reset a User Password

```powershell
Set-ADAccountPassword `
    -Identity <username> `
    -Reset `
    -NewPassword (Read-Host -AsSecureString "Enter temporary password")
```

### What Each Part Means

| Parameter | Purpose |
|---|---|
| `-Identity <username>` | Identifies the account whose password is being changed. |
| `-Reset` | Indicates an administrative password reset rather than a user changing their own password. |
| `-NewPassword` | Supplies the new password as a secure string. |
| `Read-Host -AsSecureString` | Prompts securely for the password rather than storing it in plain text. |

## Require Password Change at Next Sign-In

```powershell
Set-ADUser -Identity <username> -ChangePasswordAtLogon $true
```

`$true` is a PowerShell Boolean value meaning “true” or “enabled.”

To remove that requirement:

```powershell
Set-ADUser -Identity <username> -ChangePasswordAtLogon $false
```

## Remove a User Object

`Remove-ADUser` deletes a user object from Active Directory.

```powershell
Remove-ADUser -Identity <username> -Confirm
```

Because deletion can have significant effects, use `-WhatIf` first.

```powershell
Remove-ADUser -Identity <username> -WhatIf
```

Follow approved retention, records, offboarding, and change-management procedures before deleting an account object.
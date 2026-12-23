**On this page:** [Unlock](#unlock-an-account) | [Reset a password](#reset-a-password) | [Create](#create-a-user) | [Edit](#edit-a-user) | [Rename](#rename-a-user) | [Disable or enable](#disable-or-enable-an-account) | [Set an expiration date](#set-an-expiration-date)

In every command, `-Identity jsmith` selects the user by username. Preview changes with `-WhatIf`, as described in [Making changes safely](Making-Changes-Safely).

## Unlock an account

AD locks an account after too many incorrect passwords, to prevent password guessing. The limit is set by the [password policy](Your-Environment#password-policy).

```powershell
Get-ADUser -Identity jsmith -Properties LockedOut
Unlock-ADAccount -Identity jsmith
```

| Line | Purpose |
|---|---|
| 1 | Displays the user. `-Properties` requests `LockedOut`, which is not shown by default. `LockedOut` is `True` if the account is locked |
| 2 | Clears the lockout. The password does not change |

If the account locks again shortly afterward, a device or service is probably still using an old password. Common sources are a phone's email app, a mapped network drive, a scheduled task, or a session left signed in on another computer.

## Reset a password

```powershell
$password = Read-Host -Prompt 'New password' -AsSecureString
Set-ADAccountPassword -Identity jsmith -Reset -NewPassword $password
Set-ADUser -Identity jsmith -ChangePasswordAtLogon $true
```

| Part | Meaning |
|---|---|
| `Read-Host -Prompt 'New password'` | Displays "New password" and waits for input |
| `-AsSecureString` | Hides the input and stores it in protected form, as password parameters require. It also keeps the password out of the command history |
| `$password =` | Stores the input in a variable |
| `Set-ADAccountPassword` | Changes the password of an account |
| `-Reset` | Performs an administrative reset, which does not require the current password |
| `-NewPassword $password` | Supplies the stored password |
| `Set-ADUser` | Modifies other settings of the user |
| `-ChangePasswordAtLogon $true` | Requires the user to choose a new password at the next sign-in, so that the administrator no longer knows it |

> **Note:** A password reset does not unlock an account. If the account is also locked, run `Unlock-ADAccount`. In addition, `-ChangePasswordAtLogon` cannot be used with accounts set to `PasswordNeverExpires`.

## Create a user

This example uses [splatting](Basic-Command-Structure#splatting): the settings are listed first, then passed to the command.

```powershell
$newUser = @{
    Name                  = 'Jane Smith'
    GivenName             = 'Jane'
    Surname               = 'Smith'
    DisplayName           = 'Jane Smith'
    SamAccountName        = 'jsmith'
    UserPrincipalName     = 'jsmith@example.com'
    Path                  = 'OU=Staff,DC=example,DC=com'
    AccountPassword       = Read-Host -Prompt 'Initial password' -AsSecureString
    ChangePasswordAtLogon = $true
    Enabled               = $true
}
New-ADUser @newUser
```

`$newUser` stores the list, and `@newUser` passes it to `New-ADUser`, which creates the account.

| Setting | Meaning | Depends on the environment? |
|---|---|---|
| `Name` | The name of the object in AD. The only setting that is always required. It must be unique within the OU | Format may vary |
| `GivenName`, `Surname` | First and last name | No |
| `DisplayName` | The name shown in address books | Format may vary |
| `SamAccountName` | The username. It must be unique in the domain, with a maximum of 20 characters | **Yes**, naming convention |
| `UserPrincipalName` | The sign-in name in email format | **Yes**, [suffix after the `@`](Your-Environment#sign-in-suffixes) |
| `Path` | The DN of the OU in which to create the user. If omitted, the [default location](Your-Environment#default-locations) is used | **Yes** |
| `AccountPassword` | The initial password, requested by `Read-Host` when the list is created | **Yes**, password policy |
| `ChangePasswordAtLogon` | Requires a new password at the first sign-in | No |
| `Enabled` | Whether the account can be used. Without a valid password, it remains disabled | No |

> **Important:** If the password does not meet the policy, an error is displayed but **the account is still created** in a disabled state. Running the command again fails because the account already exists. Instead, set a valid password and enable the account:

```powershell
$password = Read-Host -Prompt 'New password' -AsSecureString
Set-ADAccountPassword -Identity jsmith -Reset -NewPassword $password
Enable-ADAccount -Identity jsmith
```

## Edit a user

```powershell
Set-ADUser -Identity jsmith -Title 'Team Lead' -Department 'IT' -Office 'Headquarters'
Set-ADUser -Identity jsmith -Manager bjones
Set-ADUser -Identity jsmith -Clear title
```

| Part | Meaning |
|---|---|
| `-Title`, `-Department`, `-Office` | Replace the existing value with the new one. Properties that are not listed remain unchanged |
| `-Manager bjones` | Sets the manager, identified by username or DN |
| `-Clear title` | Removes the value and leaves the attribute empty |

### Attributes without their own parameter

`Set-ADUser` has parameters for common attributes only. Set any other attribute with `-Replace`:

```powershell
Set-ADUser -Identity jsmith -Replace @{ extensionAttribute1 = 'Contractor' }
```

| Part | Meaning |
|---|---|
| `-Replace` | Sets an attribute to a value, overwriting any existing value |
| `@{ }` | A list of names paired with values |
| `extensionAttribute1` | The attribute. This one exists only if Microsoft Exchange has extended the schema |
| `'Contractor'` | The new value |

`-Replace` and `-Clear` require the attribute's **LDAP name**, the internal name used by AD. It sometimes differs from the PowerShell name:

| PowerShell parameter | LDAP name |
|---|---|
| `-Title` | `title` |
| `-Surname` | `sn` |
| `-EmailAddress` | `mail` |
| `-Office` | `physicalDeliveryOfficeName` |

## Rename a user

A name is stored in several places, so a change of last name takes two commands:

```powershell
Set-ADUser -Identity jsmith -Surname 'Lee' -DisplayName 'Jane Lee'
Get-ADUser -Identity jsmith | Rename-ADObject -NewName 'Jane Lee'
```

| Part | Meaning |
|---|---|
| `-Surname`, `-DisplayName` | Update the last name and the address book name |
| `Get-ADUser ... \|` | Finds the user and passes it on. `Rename-ADObject` does not accept a username directly |
| `Rename-ADObject -NewName` | Changes the name of the object itself, and therefore its DN |

The username remains `jsmith`. Changing a username can affect email, user profiles and connected applications, so coordinate with the owners of those systems first.

## Disable or enable an account

```powershell
Disable-ADAccount -Identity jsmith
Enable-ADAccount -Identity jsmith
```

`Disable-ADAccount` prevents new sign-ins while keeping the account, its group memberships and its settings. `Enable-ADAccount` reverses it.

When an employee leaves, disabling is normally the first step, and [deletion](Moving-and-Deleting-AD-Objects#disable-or-delete) follows later, if at all.

> **Note:** Disabling an account does not end sessions that are already open. Access granted before the change can last for several hours. In urgent cases, also sign the user out of their devices and cloud services.

## Set an expiration date

An expiration date disables sign-in automatically, which is useful for contractors and temporary staff.

```powershell
Set-ADAccountExpiration -Identity jsmith -DateTime '2027-07-01'
Clear-ADAccountExpiration -Identity jsmith
```

| Part | Meaning |
|---|---|
| `Set-ADAccountExpiration` | Sets the date on which the account stops working |
| `-DateTime '2027-07-01'` | The moment of expiration. Without a time, it is midnight at the **start** of that day |
| `Clear-ADAccountExpiration` | Removes the date, so the account never expires |

To allow access through June 30, enter July 1, as shown above. The Active Directory Users and Computers console displays the same setting as "End of June 30," so the two appear one day apart.

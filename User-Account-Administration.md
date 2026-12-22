First time making changes? Read [Making changes safely](Making-Changes-Safely) first.

**On this page:** [Unlock](#unlock-an-account) · [Reset password](#reset-a-password) · [Create](#create-a-user) · [Edit](#edit-details) · [Disable](#disable-or-enable-an-account) · [Expiration](#set-an-expiration-date)

## Unlock an account

```powershell
Unlock-ADAccount jsmith
```

This clears a lockout from too many wrong passwords. The password stays the same.

If it locks again within minutes, something is still using the old password. Common culprits are a phone's email app, a mapped drive, or a session left open on another PC.

## Reset a password

```powershell
$password = Read-Host 'New password' -AsSecureString
Set-ADAccountPassword jsmith -Reset -NewPassword $password
Set-ADUser jsmith -ChangePasswordAtLogon $true
```

- `Read-Host -AsSecureString` hides what you type and keeps it out of your command history.
- `-Reset` means you don't need the old password.
- The last line makes them pick their own password at next sign-in. It won't work on accounts set to `PasswordNeverExpires`.

A reset doesn't unlock the account. If it's locked too, run `Unlock-ADAccount` as well.

## Create a user

```powershell
$newUser = @{
    Name                  = 'Jane Smith'
    GivenName             = 'Jane'
    Surname               = 'Smith'
    DisplayName           = 'Jane Smith'
    SamAccountName        = 'jsmith'                       # username
    UserPrincipalName     = 'jsmith@example.com'           # sign-in name
    Path                  = 'OU=Staff,DC=example,DC=com'   # OU to create it in
    AccountPassword       = Read-Host 'First password' -AsSecureString
    ChangePasswordAtLogon = $true
    Enabled               = $true
}
New-ADUser @newUser
```

Only `Name` is strictly required, but an account made without a password stays disabled.

> ⚠️ **If the password breaks the rules, you get an error and the account is still created, but disabled.** Don't run the command again. Set a better password, then enable it:
>
> ```powershell
> Set-ADAccountPassword jsmith -Reset -NewPassword (Read-Host 'New password' -AsSecureString)
> Enable-ADAccount jsmith
> ```

**Check locally:** the OU path, how usernames are built, the part after `@`, and the password rules. [Your environment](Your-Environment) shows how to find each one.

## Edit details

```powershell
Set-ADUser jsmith -Title 'Team Lead' -Department 'IT' -Office 'Headquarters'
Set-ADUser jsmith -Manager bjones
Set-ADUser jsmith -Clear title        # empty a field
```

### Fields without their own parameter

Custom fields go through `-Replace`, using the attribute's name in AD:

```powershell
Set-ADUser jsmith -Replace @{ extensionAttribute1 = 'Contractor' }
```

What these fields are for, and whether they exist, is up to your organization.

> 💡 The name in AD sometimes differs from the PowerShell one. `-Office` is `physicalDeliveryOfficeName`, `-Surname` is `sn` and `-EmailAddress` is `mail`. `-Clear` and `-Replace` need the AD version.

### Change a name

`Set-ADUser` updates the last name and display name. The object's own name needs `Rename-ADObject`:

```powershell
Set-ADUser jsmith -Surname 'Lee' -DisplayName 'Jane Lee'
Get-ADUser jsmith | Rename-ADObject -NewName 'Jane Lee'
```

The username is still `jsmith`. Changing that can affect email, profiles and other systems, so ask first.

## Disable or enable an account

```powershell
Disable-ADAccount jsmith
Enable-ADAccount jsmith
```

Disabling keeps the account, its groups and its settings, so it's easy to reverse. When someone leaves, disable first and [delete later](Moving-and-Deleting-AD-Objects#disable-or-delete), if at all.

Someone already signed in may stay connected for a while. In an urgent case, sign them out of their devices too.

## Set an expiration date

Useful for contractors and interns.

```powershell
Set-ADAccountExpiration jsmith -DateTime '2027-07-01'   # last working day: June 30
Clear-ADAccountExpiration jsmith                        # never expire
```

> ⚠️ **Use the day after their last day.** A date without a time means midnight at the *start* of that day. The Active Directory Users and Computers window shows the same setting as "End of June 30", so the two look one day apart.

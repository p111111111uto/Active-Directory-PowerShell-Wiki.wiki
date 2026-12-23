These names can be used with `-Properties`, `-Filter` and `Select-Object`. Properties marked **Default** are always returned. Request the others with `-Properties`.

## Identity and contact details

| Property | Returned | Meaning |
|---|---|---|
| `Name` | Default | The name of the object in AD, usually the full name |
| `GivenName` | Default | First name |
| `Surname` | Default | Last name |
| `SamAccountName` | Default | Username |
| `UserPrincipalName` | Default | Sign-in name in email format. It can differ from the email address |
| `DisplayName` | On request | The name shown in address books |
| `EmailAddress` | On request | Email address |
| `Title`, `Department`, `Office` | On request | Job title, department and office location |
| `Manager` | On request | The manager, stored as a DN |
| `Description` | On request | Free text, often used for administrative notes |

## Account status

| Property | Returned | Meaning |
|---|---|---|
| `Enabled` | Default | `False` means that an administrator disabled the account |
| `LockedOut` | On request | `True` means that too many incorrect passwords were entered |
| `AccountExpirationDate` | On request | When the account stops working. Blank means never |
| `PasswordExpired` | On request | Whether the password must be changed before sign-in |
| `PasswordLastSet` | On request | When the password was last changed. Blank usually means that a change is required at the next sign-in |
| `PasswordNeverExpires` | On request | Whether the account is exempt from password expiration |

*Disabled*, *locked* and *expired* are separate conditions, and each has its own fix:

| Condition | Cause | Resolution |
|---|---|---|
| Disabled | An administrator's action | `Enable-ADAccount` |
| Locked | Too many failed sign-in attempts | `Unlock-ADAccount` |
| Account expired | The expiration date has passed | `Set-ADAccountExpiration` or `Clear-ADAccountExpiration` |
| Password expired | The password is too old | The user changes it, or an administrator resets it |

### Check why a user cannot sign in

```powershell
$status = 'Enabled', 'LockedOut', 'AccountExpirationDate', 'PasswordExpired', 'PasswordLastSet'
Get-ADUser -Identity jsmith -Properties $status | Format-List -Property $status
```

Line 1 stores five property names in a variable, `$status`. Line 2 retrieves the user with `Get-ADUser -Identity` and uses that list twice: `-Properties` retrieves the values, and `Format-List -Property` displays only those, one per line.

## Sign-in activity

All of these are returned on request.

| Property | Meaning |
|---|---|
| `LastLogonDate` | The most recent recorded sign-in. It can be up to about 14 days behind |
| `LastBadPasswordAttempt` | The last incorrect password, as recorded by the domain controller that answered |
| `BadLogonCount` | The number of incorrect passwords counted by that domain controller. This value is not shared, so others may differ |
| `whenCreated`, `whenChanged` | When the object was created and last modified |

## Location and identifiers

| Property | Returned | Meaning |
|---|---|---|
| `DistinguishedName` | Default | The full path to the object |
| `CanonicalName` | On request | The same path in a simpler format: `example.com/Staff/Jane Smith` |
| `MemberOf` | On request | The groups to which the user directly belongs. It omits the primary group, which is normally Domain Users |
| `SID`, `ObjectGUID` | Default | Permanent identifiers that remain the same after a rename |
| `ObjectClass` | Default | The type of object, such as `user` |

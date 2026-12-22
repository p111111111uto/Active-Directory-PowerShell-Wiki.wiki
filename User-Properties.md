Names to use with `-Properties`, `-Filter` and `Select-Object`. Anything not marked ✅ has to be requested with `-Properties`.

## Who they are

| Property | What it is | Shown by default |
|---|---|---|
| `Name` | The object's name in AD, often the full name | ✅ |
| `GivenName`, `Surname` | First and last name | ✅ |
| `SamAccountName` | Username | ✅ |
| `UserPrincipalName` | Email-style sign-in name. Not always their real email | ✅ |
| `DisplayName` | The name shown in address books | |
| `EmailAddress` | Email address | |
| `Title`, `Department`, `Office` | Job details | |
| `Manager` | Their manager, as a DN | |
| `Description` | Free text, often used for admin notes | |

## Can they sign in?

| Property | What it is | Shown by default |
|---|---|---|
| `Enabled` | `False` means someone turned the account off | ✅ |
| `LockedOut` | Too many wrong passwords | |
| `AccountExpirationDate` | When the account stops working. Blank means never | |
| `PasswordExpired` | Whether the password is past its limit | |
| `PasswordLastSet` | When it was last changed. Blank usually means they must change it at next sign-in | |
| `PasswordNeverExpires` | Exempt from password expiry | |

Check them all at once when someone says they can't sign in:

```powershell
$signin = 'LockedOut', 'AccountExpirationDate', 'PasswordExpired', 'PasswordLastSet'
Get-ADUser jsmith -Properties $signin |
    Format-List (@('Name', 'Enabled') + $signin)
```

## Activity

| Property | What it is |
|---|---|
| `LastLogonDate` | Last sign-in, up to about two weeks behind |
| `LastBadPasswordAttempt` | Last wrong password, as seen by the domain controller you asked |
| `BadLogonCount` | Wrong passwords counted by that domain controller. Others may disagree |
| `whenCreated`, `whenChanged` | When the object was created and last changed |

## Where they are

| Property | What it is | Shown by default |
|---|---|---|
| `DistinguishedName` | Full address in AD | ✅ |
| `CanonicalName` | The same address in a friendlier form: `example.com/Staff/Jane Smith` | |
| `MemberOf` | Groups they are directly in, except their primary group (usually Domain Users) | |
| `SID`, `ObjectGUID` | Permanent IDs that survive renames and moves | ✅ |

`Get-ADUser` retrieves one or more Active Directory user objects.

# Basic user lookup

```powershell
Get-ADUser -Identity jsmith
```

`-Identity` commonly accepts:

```powershell
Get-ADUser -Identity jsmith
Get-ADUser -Identity "John Smith"
Get-ADUser -Identity "CN=John Smith,OU=Users,DC=example,DC=gov"
```

The most common value is the user’s **SamAccountName**, such as `jsmith`.

### Request additional properties

```powershell
Get-ADUser -Identity jsmith -Properties LastLogonDate
Get-ADUser -Identity jsmith -Properties Department, Title, Manager, EmailAddress
Get-ADUser -Identity jsmith -Properties *
```

### Display selected fields

```powershell
Get-ADUser -Identity jsmith -Properties LastLogonDate, Department, Title |
    Select-Object Name, SamAccountName, Enabled, Department, Title, LastLogonDate
```

`Select-Object` controls which properties are displayed. It does not modify the AD object.

### Show all retrieved properties vertically

```powershell
Get-ADUser -Identity jsmith -Properties * |
    Format-List *
```

In this example, `Format-List *` means display every property returned by the command as a list.

### Common user properties

| Property | Meaning |
|---|---|
| `Name` | Object name in AD |
| `SamAccountName` | Legacy logon name, commonly used as the username |
| `UserPrincipalName` | Sign-in name, often formatted like an email address |
| `DisplayName` | Displayed name |
| `GivenName` | First name |
| `Surname` | Last name |
| `EmailAddress` | Email attribute, if populated |
| `Enabled` | Whether the account is enabled |
| `LockedOut` | Whether the account is currently locked |
| `Department` | Department field |
| `Title` | Job title field |
| `Manager` | Distinguished Name of the manager object |
| `Office` | Office or location field |
| `Description` | Description field |
| `WhenCreated` | Date the AD object was created |
| `Modified` | Date the AD object was last modified |
| `PasswordLastSet` | Date the password was last changed |
| `PasswordExpired` | Whether the password is expired |
| `PasswordNeverExpires` | Whether password expiration is disabled |
| `AccountExpirationDate` | Date the account expires, if configured |
| `LastLogonDate` | Replicated approximation of the user’s most recent domain logon |
| `LastBadPasswordAttempt` | Most recent bad-password attempt |
| `BadLogonCount` | Failed logon count, which can vary by domain controller |
| `CanonicalName` | Friendly AD path |
| `DistinguishedName` | Full LDAP path of the object |
| `ObjectGUID` | Unique AD object identifier |
| `SID` | Security Identifier for the account |

Example user lookup:

```powershell
Get-ADUser -Identity jsmith -Properties `
    DisplayName, UserPrincipalName, EmailAddress, Department, Title, Manager, `
    Enabled, LockedOut, PasswordLastSet, PasswordNeverExpires, `
    AccountExpirationDate, LastLogonDate |
    Select-Object Name, SamAccountName, DisplayName, UserPrincipalName,
    EmailAddress, Department, Title, Manager, Enabled, LockedOut,
    PasswordLastSet, PasswordNeverExpires, AccountExpirationDate, LastLogonDate
```

The backtick (`` ` ``) continues a command on the next line. It is optional.
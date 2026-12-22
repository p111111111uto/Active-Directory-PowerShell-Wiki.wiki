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

## Request additional properties

```powershell
Get-ADUser -Identity jsmith -Properties LastLogonDate
Get-ADUser -Identity jsmith -Properties Department, Title, Manager, EmailAddress
Get-ADUser -Identity jsmith -Properties *
```

## Display selected fields

```powershell
Get-ADUser -Identity jsmith -Properties LastLogonDate, Department, Title |
    Select-Object Name, SamAccountName, Enabled, Department, Title, LastLogonDate
```

`Select-Object` controls which properties are displayed. It does not modify the AD object.

## Show all retrieved properties vertically

```powershell
Get-ADUser -Identity jsmith -Properties * |
    Format-List *
```

In this example, `Format-List *` means display every property returned by the command as a list.

## Common user properties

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

# Important `Get-ADUser` Parameters

## `-Identity`

Retrieves one specific user.

```powershell
Get-ADUser -Identity jsmith
```

Use this when you already know a unique identifier, such as the username or Distinguished Name.

## `-Properties`

Requests additional AD attributes.

```powershell
Get-ADUser -Identity jsmith -Properties LastLogonDate
```

```powershell
Get-ADUser -Identity jsmith -Properties Department, Title, Manager
```

```powershell
Get-ADUser -Identity jsmith -Properties *
```

## `-Filter`

Searches AD using a condition.

```powershell
Get-ADUser -Filter 'Department -eq "Information Technology"'
```

Common filter operators:

| Operator | Meaning |
|---|---|
| `-eq` | Equals |
| `-ne` | Does not equal |
| `-like` | Matches a wildcard pattern |
| `-notlike` | Does not match a wildcard pattern |
| `-gt` | Greater than |
| `-ge` | Greater than or equal to |
| `-lt` | Less than |
| `-le` | Less than or equal to |
| `-and` | Both conditions must be true |
| `-or` | Either condition may be true |
| `-not` | Negates a condition |

Examples:

```powershell
Get-ADUser -Filter 'Enabled -eq $true'
```

```powershell
Get-ADUser -Filter 'Department -eq "Human Resources"'
```

```powershell
Get-ADUser -Filter 'SamAccountName -like "svc*"'
```

```powershell
Get-ADUser -Filter 'Name -like "*Smith*"'
```

```powershell
Get-ADUser -Filter 'Enabled -eq $true -and Department -eq "Information Technology"'
```

Use single quotes around the filter expression unless you need PowerShell to expand a variable.

## `-SearchBase`

Limits the search to a specific organizational unit or container.

```powershell
Get-ADUser -Filter * -SearchBase "OU=Users,DC=example,DC=gov"
```

The value is an AD **Distinguished Name** or **DN**.

| Prefix | Meaning |
|---|---|
| `CN` | Common Name, often used for individual objects or containers |
| `OU` | Organizational Unit |
| `DC` | Domain Component |

Example Distinguished Name:

```text
CN=John Smith,OU=Employees,OU=Headquarters,DC=example,DC=gov
```

Find a user’s Distinguished Name:

```powershell
Get-ADUser -Identity jsmith -Properties DistinguishedName |
    Select-Object Name, DistinguishedName
```

## `-SearchScope`

Controls how deeply the search goes under the `-SearchBase`.

```powershell
Get-ADUser -Filter * `
    -SearchBase "OU=Users,DC=example,DC=gov" `
    -SearchScope Subtree
```

| Value | Meaning |
|---|---|
| `Base` | Search only the exact object specified by `-SearchBase` |
| `OneLevel` | Search objects directly inside that OU, not child OUs |
| `Subtree` | Search the OU and all child OUs |

## `-Server`

Queries a specified domain controller or domain.

```powershell
Get-ADUser -Identity jsmith -Server "dc01.example.gov"
```

## `-Credential`

Prompts for alternate credentials to use for the command.

```powershell
Get-ADUser -Identity jsmith -Credential (Get-Credential)
```

Use alternate credentials only in accordance with approved access-control procedures.
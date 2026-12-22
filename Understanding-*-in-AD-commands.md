> The asterisk __*__ is a **wildcard**. Its meaning depends on where it appears.

# ` -Properties *`
```powershell
Get-ADUser -Identity jsmith -Properties *
```
This means: **return all available user attributes**, including the default properties and additional AD attributes that `Get-ADUser` normally does not return.

Without `-Properties`, you receive a small default set of fields: <br>
```powershell
Get-ADUser -Identity jsmith
```
`-Properties *` is useful when you are investigating an object or do not know the attribute name you need. It can produce a large output and may be slower when used against many accounts.

A better practice is to request only what you need:
```powershell
Get-ADUser -Identity jsmith -Properties LastLogonDate, Department, Title
```
# `-Filter *`
```powershell
Get-ADUser -Filter *
```
This means: **find all user objects within the search scope.**

For example:
```powershell
Get-ADUser -Filter * -SearchBase "OU=Users,DC=example,DC=gov"
```
This retrieves all users located in that OU and its child OUs, unless you change the search scope.

# Wildcards in searches

```powershell
Get-ADUser -Filter 'Name -like "*Smith*"'
```
This finds users whose name contains `Smith`. <br>
`'Name -like "*Smith*"'` Defines the search condition:
* `Name` is the Active Directory user object's name, commonly the user's display or full name.
* `-like` performs wildcard pattern matching.
* `*Smith*` means “any characters before or after Smith.”

| Pattern | Meaning |
|---|---|
| `"Smith*"` | Starts with `Smith` |
| `"*Smith"` | Ends with `Smith` |
| `"*Smith*"` | Contains `Smith` anywhere |
| `"J*"` | Starts with the letter `J` |
| `"*"` | Matches anything |

Example, find usernames beginning with `jsmi`:

```powershell
Get-ADUser -Filter 'SamAccountName -like "jsmi*"'
```
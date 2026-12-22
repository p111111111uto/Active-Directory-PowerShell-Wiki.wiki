A typical AD command looks like this:

```powershell
Get-ADUser -Identity jsmith -Properties LastLogonDate
```
| Component | Meaning |
|---|---|
| `Get-ADUser` | Cmdlet that retrieves AD user objects |
| `-Identity` | Parameter used to identify one object |
| `jsmith` | Value passed to the `-Identity` parameter |
| `-Properties LastLogonDate` | Requests an additional property |

PowerShell cmdlets commonly use a **Verb-Noun** format.

| Verb | Meaning |
|---|---|
| `Get` | Retrieve information |
| `Search` | Find objects meeting a condition |
| `New` | Create an object |
| `Set` | Modify object properties |
| `Add` | Add a member or object |
| `Remove` | Remove a member or object |
| `Enable` | Enable an account |
| `Disable` | Disable an account |
| `Unlock` | Unlock an account |
| `Move` | Move an AD object to another location |
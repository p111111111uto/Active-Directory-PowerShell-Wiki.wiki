Search this page (Ctrl+F) for a distinctive part of the error message. The wording may vary slightly between versions.

## Connection errors

| Error | Cause | Resolution |
|---|---|---|
| `The term 'Get-ADUser' is not recognized` | The AD module is not installed | [Install the module](Before-We-Begin#install-the-module) |
| `Unable to find a default server with Active Directory Web Services running` | No domain controller could be reached. Active Directory Web Services is the service that answers PowerShell requests | Connect to the organization's network or VPN, and confirm that the computer belongs to the domain. If it still fails, a firewall may be blocking TCP port 9389 |
| `Unable to contact the server` | The server named in `-Server` is incorrect or unavailable | Check the name, or omit `-Server` to let PowerShell choose |

## Object not found

| Error | Cause | Resolution |
|---|---|---|
| `Cannot find an object with identity` | The username is misspelled, or a full name or email address was used | [Search with a filter](Finding-Objects#search-with-a-filter) |
| The same error for a computer | The command requires the `$` at the end of the name | Use `'PC-012$'`. See [the explanation](Computer-Account-Administration#the--in-computer-names) |
| `Directory object not found` | A DN refers to a location that does not exist | [List the OUs](Your-Environment#domain-and-ous) and copy the DN |
| `The object name has bad syntax` | A DN is not formatted correctly | Check for missing commas, missing quotation marks, or a missing `OU=`, `CN=` or `DC=` |
| `One or more properties are invalid` | A name in `-Properties` does not exist in this environment | Check the spelling. The attribute may belong to [a product that is not installed](Your-Environment#what-varies-between-organizations) |
| No error and no results | Nothing matched the filter, or a property name in it is misspelled | Test the filter with a value that is known to exist |
| A blank column | The property was not retrieved, or it has no value | Add it to [`-Properties`](Finding-Objects#request-additional-properties) |

## Change rejected

| Error | Cause | Resolution |
|---|---|---|
| `Insufficient access rights to perform the operation` | The account has no permission to change that object | Use [an administrative account](Before-We-Begin#use-a-separate-administrative-account), or request access |
| `Access is denied` when moving or deleting | The object has deletion protection, or permission is missing | Check the [protection](Organizational-Unit-Administration#deletion-protection) first, then the permissions |
| `The password does not meet the length, complexity, or history requirement` | The password does not comply with the policy | Review the [password policy](Your-Environment#password-policy). If this occurred while creating a user, [the account already exists](User-Account-Administration#create-a-user) |
| `The specified account already exists` | The username or object name is already in use | Search for it. It may remain from an earlier attempt |
| `only on a leaf object` | Other objects are stored beneath this one | See [computers](Computer-Account-Administration#only-on-a-leaf-object-error) or [OUs](Organizational-Unit-Administration#delete-an-ou) |

## The command succeeded, but the result is unexpected

| Symptom | Explanation |
|---|---|
| The change is not visible | Another domain controller has not received it yet. See [replication](Making-Changes-Safely#account-for-replication) |
| A user was added to a group but has no access | Group membership is read at sign-in. The user must sign out and sign in again |
| An account repeatedly locks | A device or service is using an old password. See [unlocking an account](User-Account-Administration#unlock-an-account) |
| An expiration date appears one day off | PowerShell and the graphical console display it differently. See [expiration dates](User-Account-Administration#set-an-expiration-date) |

## Display the full error

```powershell
$Error[0] | Format-List -Property * -Force
```

| Part | Meaning |
|---|---|
| `$Error[0]` | The most recent error. PowerShell keeps a list, and `[0]` selects the first entry |
| `Format-List -Property *` | Displays every detail, one per line |
| `-Force` | Includes information that is normally hidden |

Remove usernames, domain names and server names before sharing an error publicly.

Search this page for a few words from your error. Wording can vary a little between versions.

## Can't connect

| Error says | Usually means | Try |
|---|---|---|
| `The term 'Get-ADUser' is not recognized` | The module isn't installed | [Install it](Before-We-Begin#install-the-module) |
| `Unable to find a default server with Active Directory Web Services running` | Your PC can't reach a domain controller, or isn't on the domain | Connect to the work network or VPN. If it still fails, a firewall may be blocking port 9389 |
| `Unable to contact the server` | The server you named is wrong or down | Check the name after `-Server`, or leave `-Server` out |

## Can't find it

| Error says | Usually means | Try |
|---|---|---|
| `Cannot find an object with identity` | A typo, or you used a full name or email address | [Search with a filter](Finding-Objects#you-know-something-else) |
| The same, for a computer | A shared command needs the `$` | `'PC-012$'` ([why](Computer-Account-Administration)) |
| `Directory object not found` | The OU path is wrong | Copy the real path from `Get-ADOrganizationalUnit -Filter *` |
| `The object name has bad syntax` | The DN is badly formed | Look for a missing comma, or `CN=` where `OU=` should be |
| `One or more properties are invalid` | That property name doesn't exist in your AD | Check the spelling. It may also be [an extra field you don't have](Your-Environment#what-else-varies) |
| Nothing at all | The filter matched nothing, or a property name in it is misspelled | Test with something you know exists |
| A blank column | The property wasn't fetched | Add it to [`-Properties`](Finding-Objects#show-more-details) |

## Can't change it

| Error says | Usually means | Try |
|---|---|---|
| `Insufficient access rights to perform the operation` | Your account has no rights over that object | Use your admin account with `-Credential`, or ask for access |
| `Access is denied` when moving or deleting | The object is protected from deletion | [Turn off protection](Organizational-Unit-Administration#move-an-ou). If it's already off, it's a rights problem |
| `The password does not meet the length, complexity, or history requirement` | The password breaks the rules | Check `Get-ADDefaultDomainPasswordPolicy`. If you were creating a user, [the account now exists](User-Account-Administration#create-a-user) |
| `The specified account already exists` | That username or name is taken | Search for it. It may be left over from a failed attempt |
| `only on a leaf object` | Something is stored inside it | For [computers](Computer-Account-Administration#delete), check for BitLocker keys. For [OUs](Organizational-Unit-Administration#delete-an-ou), empty it first |

## It worked, but...

**The change isn't visible.** Another domain controller may not have it yet. Wait, or [compare using `-Server`](Making-Changes-Safely#the-change-isnt-showing-up).

**They're in the group but still have no access.** They need to sign out and back in.

**The account keeps locking.** Something is [still using the old password](User-Account-Administration#unlock-an-account).

**The expiration date looks a day off.** It's [the same moment shown two ways](User-Account-Administration#set-an-expiration-date).

## See the full error

```powershell
$Error[0] | Format-List * -Force
```

Remove names, domains and server addresses before you paste an error anywhere public.

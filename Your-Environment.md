**The commands and their parameters are the same everywhere, because they come from Microsoft's module. The values you give them depend on how your organization set up AD.** `-Path` always means "create it here", but only your AD knows which "here" exists.

## Find your values

All of these only read.

| You need | Run | Used in |
|---|---|---|
| Your domain's DN | `(Get-ADDomain).DistinguishedName` | Every `-Path`, `-SearchBase` and `-TargetPath` |
| Your OUs | `Get-ADOrganizationalUnit -Filter * \| Select-Object DistinguishedName` | Same as above |
| Where new users land without `-Path` | `(Get-ADDomain).UsersContainer` | `New-ADUser` |
| Where newly joined PCs land | `(Get-ADDomain).ComputersContainer` | Finding a new PC |
| Extra sign-in suffixes (the part after `@`) | `(Get-ADForest).UPNSuffixes` | `-UserPrincipalName` |
| Password rules | `Get-ADDefaultDomainPasswordPolicy` | Resets and new users |
| Your domain controllers | `Get-ADDomainController -Filter * \| Select-Object Name, Site` | `-Server` |
| Whether the Recycle Bin is on | `Get-ADOptionalFeature -Filter 'Name -like "Recycle*"' \| Select-Object Name, EnabledScopes` | [Restoring deleted objects](Moving-and-Deleting-AD-Objects#restore-something-you-deleted) |

An empty `EnabledScopes` means the Recycle Bin is off.

The quickest way to learn local naming habits is to copy from someone who is already set up correctly:

```powershell
Get-ADUser jsmith -Properties * | Format-List
```

> 🔒 Keep your real values in private notes. Don't put domain names, OUs or usernames from work in a public repository.

## What else varies

**Naming.** Usernames might be `jsmith`, `jane.smith` or an employee number. Groups often have prefixes such as `SG-` or `APP-`.

**Which fields are filled in.** `Department`, `Title` and `Manager` exist in every AD, but some places leave them empty or fill them from an HR system. If HR software owns a field, your change may be overwritten.

**Extra fields.** Products such as Microsoft Exchange add their own attributes, for example `extensionAttribute1`. Most have no parameter of their own, so you [set them with `-Replace`](User-Account-Administration#fields-without-their-own-parameter). If AD has never had Exchange, those fields may not exist.

**Password rules.** Some people, often admins, can have stricter rules than the default. See what applies to one person with `Get-ADUserResultantPasswordPolicy jsmith`. If it returns nothing, they're on the default policy.

**Connection to Microsoft 365.** Many organizations sync AD to Microsoft Entra ID, so a change you make in AD takes a while to show up in the cloud.

**What you're allowed to do.** Two people running the same command can get different results if only one has rights over that OU.

**Module version.** Newer Windows versions occasionally add parameters. `Get-Command New-ADUser -Syntax` shows what your copy supports.

Next: [Finding objects](Finding-Objects)

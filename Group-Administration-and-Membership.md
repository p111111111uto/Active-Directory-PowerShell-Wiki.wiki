Groups let you give access once, to the group, and then control it by who is a member.

**On this page:** [See members](#see-who-is-in-a-group) · [Add or remove](#add-or-remove-members) · [Create](#create-a-group) · [Which scope?](#which-type-and-scope) · [Delete](#delete-a-group)

## See who is in a group

```powershell
Get-ADGroupMember 'App-Users' | Select-Object Name, SamAccountName, objectClass
```

Groups can contain other groups. Add `-Recursive` to see everyone inside those too. It lists the people and computers and leaves out the nested groups themselves.

> ⚠️ `Get-ADGroupMember` fails on groups with more than 5,000 members by default. For those, use:
>
> ```powershell
> (Get-ADGroup 'App-Users' -Properties Members).Members
> ```

## See which groups someone is in

```powershell
Get-ADPrincipalGroupMembership jsmith | Select-Object Name
```

This shows direct memberships only. To include groups they're in through another group:

```powershell
$dn = (Get-ADUser jsmith).DistinguishedName
Get-ADGroup -LDAPFilter "(member:1.2.840.113556.1.4.1941:=$dn)" | Select-Object Name
```

That long number is a built-in AD rule meaning "follow the nesting". Copy it as is.

## Add or remove members

```powershell
Add-ADGroupMember 'App-Users' -Members jsmith
Add-ADGroupMember 'App-Users' -Members jsmith, bjones, 'PC-012$'
Remove-ADGroupMember 'App-Users' -Members jsmith
```

- The **group** comes first and the people go in `-Members`.
- Computer names need a `$` at the end.
- Windows checks groups at sign-in. People need to **sign out and back in** for the change to work, and computers need a restart.

To give a new hire the same access as a coworker, list the coworker's groups and add the ones they need. Copying everything also copies access the coworker collected over the years.

## Create a group

```powershell
$newGroup = @{
    Name          = 'App-Users'
    GroupCategory = 'Security'
    GroupScope    = 'Global'
    Path          = 'OU=Groups,DC=example,DC=com'
    Description   = 'Can sign in to the Example app'
    ManagedBy     = 'bjones'
}
New-ADGroup @newGroup
```

`ManagedBy` records who owns the group. It doesn't let them edit the member list.

**Check locally:** the OU path, the naming style (many places use prefixes such as `SG-`), and which scope your organization uses.

## Which type and scope?

**Type:** `Security` groups can give access to things. `Distribution` groups are only email lists.

**Scope** decides who can be in the group and where it can be used:

| Scope | Who can be in it | Where it can give access | Typical use |
|---|---|---|---|
| `Global` | Accounts and global groups from its own domain | Any domain in the forest, and trusted ones | A team or role: "Accounting staff" |
| `DomainLocal` | Accounts, global and universal groups from any trusted domain | Its own domain only | Access to one thing: "Can edit the Budget folder" |
| `Universal` | Accounts, global and universal groups from anywhere in the forest | Any domain in the forest, and trusted ones | Groups that span several domains |

A common design puts people in a Global group, then puts that group in a DomainLocal group that holds the permission:

```mermaid
flowchart LR
    U["👤 Jane"] --> G["👥 Accounting staff<br/>Global"] --> L["👥 Budget folder: edit<br/>DomainLocal"] --> F["📂 Budget folder"]
```

If you have a single domain and no local rule to follow, `Global` is a reasonable choice.

## Edit a group

```powershell
Set-ADGroup 'App-Users' -Description 'Can sign in to the Example app' -ManagedBy bjones
```

## Delete a group

```powershell
Remove-ADGroup 'App-Users'
```

The members' accounts aren't touched, but they lose whatever the group gave them. A new group with the same name **won't** bring that access back, because it gets a new SID.

If you aren't sure a group is still used, save the member list and empty the group for a few weeks first. If something breaks, you can add everyone back.

```powershell
Get-ADGroupMember 'App-Users' | Export-Csv .\App-Users-members.csv -NoTypeInformation
```

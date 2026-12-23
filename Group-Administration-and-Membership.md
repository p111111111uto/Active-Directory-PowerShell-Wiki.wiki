A group is a list of members. Access is granted to the group once, then controlled by adding or removing members.

**On this page:** [View members](#view-the-members-of-a-group) | [View a user's groups](#view-the-groups-of-a-user) | [Add or remove](#add-or-remove-members) | [Create](#create-a-group) | [Category and scope](#group-category-and-scope) | [Edit](#edit-a-group) | [Delete](#delete-a-group)

## View the members of a group

```powershell
Get-ADGroupMember -Identity 'App-Users' | Select-Object -Property Name, SamAccountName, objectClass
Get-ADGroupMember -Identity 'App-Users' -Recursive
```

| Part | Meaning |
|---|---|
| `Get-ADGroupMember` | Lists the direct members of a group |
| `-Identity 'App-Users'` | The group to read |
| `Select-Object -Property` | Displays only the listed properties |
| `objectClass` | The type of member: `user`, `group` or `computer` |
| `-Recursive` | Also opens any groups inside this group. It lists the users and computers found, not the nested groups themselves |

A group inside another group is called a **nested group**. Its members receive the access of the outer group.

### Groups with more than 5,000 members

By default, `Get-ADGroupMember` returns an error above 5,000 members. Read the group's `Members` property instead:

```powershell
(Get-ADGroup -Identity 'App-Users' -Properties Members).Members
```

`Get-ADGroup` retrieves the group itself, `-Properties Members` includes the member list, and `.Members` returns only that list, as DNs.

## View the groups of a user

```powershell
Get-ADPrincipalGroupMembership -Identity jsmith | Select-Object -Property Name
```

`Get-ADPrincipalGroupMembership` lists the groups to which an account directly belongs. A *principal* is any object that can be given access: a user, computer or group.

To include groups that apply through nesting:

```powershell
$dn = (Get-ADUser -Identity jsmith).DistinguishedName
Get-ADGroup -LDAPFilter "(member:1.2.840.113556.1.4.1941:=$dn)" | Select-Object -Property Name
```

| Part | Meaning |
|---|---|
| `$dn = (...).DistinguishedName` | Finds the user with `Get-ADUser` and stores the DN, which this search requires |
| `-LDAPFilter` | A search condition in LDAP syntax, the native query language of AD. It is an alternative to `-Filter` |
| `member` | The attribute to search: the member list of each group |
| `1.2.840.113556.1.4.1941` | A fixed identifier for the rule "follow nested groups." It is the same in every environment |
| `:=` | Applies that rule to the comparison |
| `$dn` | Replaced with the stored DN, because the text is in double quotation marks |

## Add or remove members

```powershell
Add-ADGroupMember -Identity 'App-Users' -Members jsmith, bjones
Add-ADGroupMember -Identity 'App-Users' -Members 'PC-012$'
Remove-ADGroupMember -Identity 'App-Users' -Members jsmith
```

| Part | Meaning |
|---|---|
| `Add-ADGroupMember` | Adds members to a group. Existing members are kept |
| `Remove-ADGroupMember` | Removes members from a group. Their accounts are not deleted |
| `-Identity` | The **group** to change |
| `-Members` | The users, computers or groups to add or remove. Separate several with commas |
| `'PC-012$'` | A computer. Its account name [ends with `$`](Computer-Account-Administration#the--in-computer-names) |

> **Note:** Windows builds the list of a user's groups at sign-in. Users must **sign out and sign in again** before a change takes effect, and computers must restart.

## Create a group

```powershell
$newGroup = @{
    Name          = 'App-Users'
    GroupCategory = 'Security'
    GroupScope    = 'Global'
    Path          = 'OU=Groups,DC=example,DC=com'
    Description   = 'Grants access to the Example application'
    ManagedBy     = 'bjones'
}
New-ADGroup @newGroup
```

| Setting | Meaning | Depends on the environment? |
|---|---|---|
| `Name` | The name of the group. Required | **Yes**, naming convention |
| `GroupCategory` | `Security` or `Distribution`. See the next section | No |
| `GroupScope` | Who can be a member, and where the group can be used. Required | **Yes**, group design |
| `Path` | The DN of the OU in which to create the group | **Yes** |
| `Description` | The purpose of the group. Useful in later reviews | No |
| `ManagedBy` | The recorded owner. This does **not** allow the owner to change the membership | **Yes** |

The list is stored in `$newGroup`, and `@newGroup` passes it to `New-ADGroup`. See [splatting](Basic-Command-Structure#splatting).

## Group category and scope

| Category | Purpose |
|---|---|
| `Security` | Can be given access to resources |
| `Distribution` | Used for email lists only. Cannot be given access |

The scope determines two things:

| Scope | Possible members | Where it can grant access | Typical use |
|---|---|---|---|
| `Global` | Users, computers and global groups from **its own domain** | Any domain in the forest, and trusting domains | A team or role, such as "Accounting staff" |
| `DomainLocal` | Accounts, global groups and universal groups from **any trusted domain**, and domain local groups from its own domain | Only **its own domain** | One resource, such as "Budget folder: edit" |
| `Universal` | Accounts, global groups and universal groups from **anywhere in the forest** | Any domain in the forest, and trusting domains | Teams that span several domains |

A common design combines the first two. Users are placed in a Global group for their role, and that group is placed in a DomainLocal group that holds the permission. Microsoft documentation calls this **AGDLP**: Accounts, Global, Domain Local, Permissions.

```mermaid
flowchart LR
    U["👤 Jane Smith<br/>Account"] --> G["👥 Accounting staff<br/>Global"] --> L["👥 Budget folder: edit<br/>Domain Local"] --> F["📂 Budget folder<br/>Permission"]
```

When someone changes roles, only the Global group needs to be updated.

## Edit a group

```powershell
Set-ADGroup -Identity 'App-Users' -Description 'Access to the Example application' -ManagedBy bjones
```

`Set-ADGroup` modifies the group's own details, here the `-Description` and the recorded owner (`-ManagedBy`). To change its members, use `Add-ADGroupMember` or `Remove-ADGroupMember`.

## Delete a group

```powershell
Get-ADGroupMember -Identity 'App-Users' | Export-Csv -Path .\App-Users-members.csv -NoTypeInformation
Remove-ADGroup -Identity 'App-Users'
```

| Line | Purpose |
|---|---|
| 1 | Reads the member list and saves it to a file with `Export-Csv`. `-Path` is the file name, and `-NoTypeInformation` omits a technical header line |
| 2 | Deletes the group, after asking for confirmation |

The members' accounts are not affected, but they lose any access that the group provided. Creating a group with the same name does not restore it, because the new group has a [different SID](Active-Directory-Basics#identifiers).

If it is unclear whether a group is still in use, remove its members first and wait. Access can then be restored by adding them back.

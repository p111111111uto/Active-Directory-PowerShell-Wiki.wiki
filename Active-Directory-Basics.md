Active Directory (AD) is a directory service: a central database of an organization's users, computers and groups. It has two main jobs.

| Job | Question it answers | Example |
|---|---|---|
| **Authentication** | Who are you? | AD checks the password when a user signs in to a work computer |
| **Authorization** | What may you access? | A file server checks the user's group memberships before opening a folder |

## Structure

```mermaid
flowchart TD
    D["🌐 example.com<br/>Domain"]
    D --> S["📁 Staff<br/>OU"]
    D --> W["📁 Workstations<br/>OU"]
    D --> G["📁 Groups<br/>OU"]
    S --> U["👤 Jane Smith<br/>User"]
    W --> C["💻 PC-012<br/>Computer"]
    G --> A["👥 App-Users<br/>Group"]
    U -. "member of" .-> A
```

| Component | Purpose |
|---|---|
| **Domain** | The boundary that contains all the objects and shares one set of accounts |
| **Forest** | One or more domains that trust each other and share the same schema (defined below) |
| **Domain controller** | A server that stores a copy of AD and processes sign-ins |
| **OU** (organizational unit) | A container for organizing objects. Policies and administrative rights can be applied to it |
| **Group** | A list of members. Access is given to the group, and every member receives it |

An object is located in exactly one OU or container, but it can belong to many groups.

## Distinguished names

A distinguished name (DN) is the full, unique path to an object. Parameters such as `-Path`, `-SearchBase` and `-TargetPath` require one. Read it from right to left, from the domain down to the object:

```text
CN=Jane Smith,OU=Staff,DC=example,DC=com
```

| Part | Stands for | Meaning here |
|---|---|---|
| `DC=com` | Domain Component | The last part of the domain name |
| `DC=example` | Domain Component | The first part. Together they form `example.com` |
| `OU=Staff` | Organizational Unit | The OU that contains the object |
| `CN=Jane Smith` | Common Name | The object itself |
| `,` | | Separates each level |

If a name contains a comma, a backslash marks it as part of the name: `CN=Smith\, Jane,OU=Staff,DC=example,DC=com`.

To avoid typing a DN by hand, retrieve it:

```powershell
(Get-ADUser -Identity jsmith).DistinguishedName
```

| Part | Meaning |
|---|---|
| `Get-ADUser` | Retrieves a user |
| `-Identity jsmith` | Selects the user whose username is `jsmith` |
| `( )` | Runs the command inside first, so that its result can be used |
| `.DistinguishedName` | Returns only that property of the result |

> **Note:** The built-in Users and Computers containers are not OUs. Their DNs begin with `CN=`, as in `CN=Users,DC=example,DC=com`. Using `OU=Users` for the built-in container returns an error.

## Identifiers

An object has several identifiers. Knowing which ones can change prevents many mistakes.

| Identifier | Example | Can it change? |
|---|---|---|
| **SamAccountName** | `jsmith` | Yes. This is the short username, limited to 20 characters for users |
| **UserPrincipalName** (UPN) | `jsmith@example.com` | Yes. This is the sign-in name in email format |
| **DistinguishedName** | `CN=Jane Smith,OU=Staff,...` | Yes. It changes when the object is moved or renamed |
| **SID** (security identifier) | `S-1-5-21-...-1104` | Not within its domain. Windows permissions refer to this value, not to the name |
| **ObjectGUID** | `3f2b8c1e-...` | No |

Because permissions refer to the SID, deleting an account and creating a new one with the same name does **not** restore its access. The new account has a different SID.

## Other terms

| Term | Meaning |
|---|---|
| **Object** | Any entry in AD, such as a user, group, computer or OU |
| **Attribute** | A single piece of data on an object, such as a job title. PowerShell calls these *properties* |
| **Schema** | The definition of which object types and attributes can exist in the forest |
| **Replication** | The process by which domain controllers copy changes to each other. It is not instant |
| **Group Policy** | Settings applied to users and computers, usually according to their OU. A set of them is a Group Policy Object (GPO) |
| **Delegation** | Granting limited administrative rights, such as permission to reset passwords in one OU |

Next: [Before we begin](Before-We-Begin)

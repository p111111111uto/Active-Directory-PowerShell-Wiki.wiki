Active Directory (AD) is a database of the people, computers and groups in an organization. When someone signs in to a work PC, AD checks the password. When they open a shared folder, their AD groups decide whether they get in.

## How it's laid out

```mermaid
flowchart TD
    D["🌐 example.com<br/>the domain"]
    D --> S["📁 Staff<br/>OU"]
    D --> W["📁 Workstations<br/>OU"]
    D --> G["📁 Groups<br/>OU"]
    S --> U["👤 Jane Smith"]
    W --> C["💻 PC-012"]
    G --> A["👥 App-Users"]
    U -. "member of" .-> A
```

OUs work like folders: an object lives in exactly one. Groups work like guest lists: a user can be on many.

## Reading a distinguished name

Many commands ask for an object's full address, called its **distinguished name** or DN. Read it from right to left, like a path that starts at the domain:

```text
CN=Jane Smith,OU=Staff,DC=example,DC=com
└─ the object  └─ the OU └─ the domain, example.com
```

| Part | Short for | Used for |
|---|---|---|
| `CN` | Common Name | The object itself, and a few built-in containers |
| `OU` | Organizational Unit | Each OU on the way to it |
| `DC` | Domain Component | Each piece of the domain name |

You rarely need to type one. PowerShell will give it to you:

```powershell
(Get-ADUser jsmith).DistinguishedName
```

> ⚠️ **The built-in Users and Computers folders are not OUs.** Their addresses start with `CN=`, as in `CN=Users,DC=example,DC=com`. Writing `OU=Users` for them gives "Directory object not found".

## Words you'll run into

| Word | Meaning |
|---|---|
| **Object** | Anything stored in AD: a user, group, computer or OU |
| **Attribute** or **property** | One piece of information on an object, such as a job title |
| **Domain controller** | A server that holds a copy of AD and answers requests. Confusingly, also shortened to DC |
| **Replication** | Domain controllers copying changes to each other. It isn't instant |
| **Forest** | One or more domains that trust each other and share a design |
| **SamAccountName** | The short username, `jsmith` |
| **UserPrincipalName (UPN)** | The email-style sign-in name, `jsmith@example.com` |
| **SID** | The ID Windows actually uses for permissions. It is never reused, so a deleted and recreated account is a stranger to every folder the old one could open |
| **Group Policy (GPO)** | Settings pushed to users and computers, usually based on their OU |
| **Delegation** | Giving someone rights over part of AD, such as resetting passwords in one OU |

Next: [Before we begin](Before-We-Begin)

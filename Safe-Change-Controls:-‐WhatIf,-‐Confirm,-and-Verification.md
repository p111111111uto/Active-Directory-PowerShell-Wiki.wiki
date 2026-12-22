Many Active Directory PowerShell commands can change user accounts, group memberships, computer objects, and Organizational Units. Before running a command that changes Active Directory, confirm:

- You are working in the correct domain or environment.
- You have the appropriate delegated permissions.
- You have confirmed the correct object identity.
- The change is authorized through your component's required process.
- You understand whether the command affects one object or many objects.

## Previewing Changes with `-WhatIf`

The `-WhatIf` parameter tells PowerShell to show what a command **would do** without actually making the change.

Example:

```powershell
Disable-ADAccount -Identity <username> -WhatIf
```

This does not disable the account. It displays a message describing the action PowerShell would take.

Use `-WhatIf` before commands that:

- Disable or enable accounts
- Add or remove group members
- Move objects between OUs
- Delete objects
- Change many objects through a script or pipeline

Example: preview adding a user to a group.

```powershell
Add-ADGroupMember -Identity "<group-name>" -Members <username> -WhatIf
```

Example: preview moving a user to another OU.

```powershell
Move-ADObject `
    -Identity "CN=Jane Smith,OU=Users,DC=example,DC=gov" `
    -TargetPath "OU=NewDepartment,DC=example,DC=gov" `
    -WhatIf
```

## Confirming Changes with `-Confirm`

The `-Confirm` parameter causes PowerShell to ask for confirmation before performing the action.

```powershell
Disable-ADAccount -Identity <username> -Confirm
```

PowerShell will display a prompt similar to:

```text
Confirm
Are you sure you want to perform this action?
[Y] Yes  [A] Yes to All  [N] No  [L] No to All  [S] Suspend  [?] Help
```

Use `-Confirm` when:

- The command affects access or account status.
- The command removes membership from a group.
- The command moves an object.
- The command deletes an object.
- You want a final check before a change is applied.

## `-WhatIf` Compared with `-Confirm`

| Parameter | What It Does | Does It Change AD? |
|---|---|---|
| `-WhatIf` | Shows the action PowerShell would take. | No |
| `-Confirm` | Prompts for approval before taking the action. | Yes, after confirmation |

A typical safe workflow is:

1. Run the command with `-WhatIf`.
2. Review the result carefully.
3. Run the command with `-Confirm`.
4. Verify the completed change with a `Get-AD...` command.

## Verify Changes Afterward

After enabling a user:

```powershell
Get-ADUser -Identity <username> -Properties Enabled |
    Select-Object Name, SamAccountName, Enabled
```

After adding a user to a group:

```powershell
Get-ADGroupMember -Identity "<group-name>" |
    Select-Object Name, SamAccountName, ObjectClass
```

After moving a user:

```powershell
Get-ADUser -Identity <username> -Properties DistinguishedName |
    Select-Object Name, SamAccountName, DistinguishedName
```

## Use `-Server` When Required

The `-Server` parameter directs a command to a particular domain controller or domain.

```powershell
Get-ADUser -Identity <username> -Server "dc01.example.gov"
```

This can be useful when an approved procedure requires validating a change on a specific domain controller.

## Avoid Broad Changes Until You Understand the Scope

Commands that use `-Filter *` can return many objects.

```powershell
Get-ADUser -Filter *
```

This command is generally safe because it only retrieves objects. However, piping many objects into a change command can affect every returned object.

For example, do not run bulk changes unless the scope, filter, approval, and expected results have been carefully reviewed.

```powershell
Get-ADUser -Filter 'Department -eq "Example Department"' |
    Disable-ADAccount -WhatIf
```

The `-WhatIf` in this example is essential because it previews the impact of a bulk action without changing accounts.

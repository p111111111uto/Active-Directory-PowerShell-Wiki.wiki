An organizational unit (OU) is a container for AD objects. OUs serve two purposes:

| Purpose | Example |
|---|---|
| Applying Group Policy | All computers in the Workstations OU receive the same security settings |
| Delegating administration | The help desk can reset passwords in the Staff OU only |

An OU cannot be given access to files or applications. Use [groups](Group-Administration-and-Membership) for that.

**On this page:** [List](#list-ous) | [View contents](#view-the-contents-of-an-ou) | [Create](#create-an-ou) | [Edit or rename](#edit-or-rename-an-ou) | [Deletion protection](#deletion-protection) | [Move](#move-an-ou) | [Delete](#delete-an-ou)

## List OUs

```powershell
Get-ADOrganizationalUnit -Filter * -Properties CanonicalName |
    Sort-Object -Property CanonicalName |
    Select-Object -Property CanonicalName
```

| Part | Meaning |
|---|---|
| `Get-ADOrganizationalUnit -Filter *` | Retrieves every OU |
| `-Properties CanonicalName` | Includes the path in the format `example.com/Staff/Interns` |
| `Sort-Object -Property CanonicalName` | Sorts by that path, which places each OU below its parent |
| `Select-Object -Property CanonicalName` | Displays only the path |

## View the contents of an OU

```powershell
Get-ADObject -Filter * -SearchBase 'OU=Staff,DC=example,DC=com' -SearchScope OneLevel
```

| Part | Meaning |
|---|---|
| `Get-ADObject` | Retrieves objects of any type |
| `-Filter *` | Applies no condition |
| `-SearchBase` | The DN of the OU to search |
| `-SearchScope OneLevel` | Lists only the objects directly inside the OU. Without it, the contents of nested OUs are included |

## Create an OU

```powershell
$newOU = @{
    Name                            = 'Interns'
    Path                            = 'OU=Staff,DC=example,DC=com'
    Description                     = 'Internship program accounts'
    ProtectedFromAccidentalDeletion = $true
}
New-ADOrganizationalUnit @newOU
```

| Setting | Meaning | Depends on the environment? |
|---|---|---|
| `Name` | The name of the new OU | **Yes** |
| `Path` | The DN of the **parent**. To create an OU at the top level, use the domain: `'DC=example,DC=com'` | **Yes** |
| `Description` | The purpose of the OU | No |
| `ProtectedFromAccidentalDeletion` | `$true` blocks deletion until the protection is turned off | No |

The list is stored in `$newOU`, and `@newOU` passes it to `New-ADOrganizationalUnit`. See [splatting](Basic-Command-Structure#splatting). The result is `OU=Interns,OU=Staff,DC=example,DC=com`.

## Edit or rename an OU

```powershell
$ou = 'OU=Interns,OU=Staff,DC=example,DC=com'
Set-ADOrganizationalUnit -Identity $ou -Description 'Internship and co-op accounts'
Rename-ADObject -Identity $ou -NewName 'Students'
```

| Part | Meaning |
|---|---|
| `$ou =` | Stores the DN, so that it does not need to be repeated |
| `Set-ADOrganizationalUnit` | Modifies the OU. `-Description` replaces its description |
| `-Identity $ou` | The OU to change. It must be a DN or GUID, because OUs have no username equivalent |
| `Rename-ADObject -NewName` | Changes the name of the OU |

Renaming an OU changes the DN of every object inside it. Scripts and applications that contain the previous DN must be updated.

## Deletion protection

A protected OU cannot be deleted or moved. Both actions return "Access is denied," even for administrators. To list OUs that are not protected:

```powershell
Get-ADOrganizationalUnit -Filter * -Properties ProtectedFromAccidentalDeletion |
    Where-Object { -not $_.ProtectedFromAccidentalDeletion } |
    Select-Object -Property DistinguishedName
```

| Part | Meaning |
|---|---|
| `-Properties ProtectedFromAccidentalDeletion` | Retrieves the protection status, which is not returned by default |
| `Where-Object { }` | Keeps only the objects that meet the condition in the braces |
| `$_` | The OU currently being checked |
| `-not` | Reverses the condition, so OUs **without** protection are kept |

## Move an OU

Turn off the protection, move the OU, then turn the protection on again:

```powershell
$old = 'OU=Interns,OU=Staff,DC=example,DC=com'
$new = 'OU=Interns,OU=HR,DC=example,DC=com'
Set-ADOrganizationalUnit -Identity $old -ProtectedFromAccidentalDeletion $false
Move-ADObject -Identity $old -TargetPath 'OU=HR,DC=example,DC=com'
Set-ADOrganizationalUnit -Identity $new -ProtectedFromAccidentalDeletion $true
```

| Part | Meaning |
|---|---|
| `$old`, `$new` | The DN of the OU before and after the move |
| `-ProtectedFromAccidentalDeletion $false` | Turns the protection off. `$true` turns it on |
| `Move-ADObject -Identity` | The object to move |
| `-TargetPath` | The **parent** in which to place the OU, not its complete new DN |

Everything inside the OU moves with it. Group Policy settings and delegated rights may differ in the new location.

## Delete an OU

Move any objects that are still needed, then run:

```powershell
$ou = 'OU=Interns,OU=Staff,DC=example,DC=com'
Get-ADObject -Filter * -SearchBase $ou
Set-ADOrganizationalUnit -Identity $ou -ProtectedFromAccidentalDeletion $false
Remove-ADOrganizationalUnit -Identity $ou
```

| Line | Purpose |
|---|---|
| 1 | Stores the DN |
| 2 | Lists the contents. An empty OU returns only the OU itself |
| 3 | Turns off the protection |
| 4 | `Remove-ADOrganizationalUnit` deletes the OU, after asking for confirmation. It returns an error if the OU is not empty |

> **Warning:** Adding `-Recursive` deletes the OU **and everything inside it**, including nested OUs that have deletion protection. Always run line 2 first.

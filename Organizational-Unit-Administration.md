An OU is a folder for AD objects. OUs exist for two reasons: to apply Group Policy to everything inside, and to let someone manage only that part of AD.

An OU can't be given access to a file or an app. That's what [groups](Group-Administration-and-Membership) are for.

## List OUs

```powershell
Get-ADOrganizationalUnit -Filter * -Properties CanonicalName |
    Sort-Object CanonicalName |
    Select-Object CanonicalName
```

Sorting by `CanonicalName` puts each OU under its parent, so the list reads like a folder tree.

See what's directly inside one:

```powershell
Get-ADObject -Filter * -SearchBase 'OU=Staff,DC=example,DC=com' -SearchScope OneLevel
```

## Create an OU

```powershell
$newOU = @{
    Name                            = 'Interns'
    Path                            = 'OU=Staff,DC=example,DC=com'   # the parent
    Description                     = 'Summer program'
    ProtectedFromAccidentalDeletion = $true
}
New-ADOrganizationalUnit @newOU
```

To create it at the top level, use the domain itself as the path: `'DC=example,DC=com'`.

## Edit or rename

OU commands need the full DN. A plain name like `Interns` won't work.

```powershell
$ou = 'OU=Interns,OU=Staff,DC=example,DC=com'
Set-ADOrganizationalUnit $ou -Description 'Summer and winter programs'
Rename-ADObject $ou -NewName 'Students'
```

Renaming or moving an OU changes the DN of everything in it. Scripts and apps that have the old path written in them will stop finding it.

## Deletion protection

A protected OU can't be moved or deleted. Both fail with **"Access is denied"**, even for admins. Find OUs without protection:

```powershell
Get-ADOrganizationalUnit -Filter * -Properties ProtectedFromAccidentalDeletion |
    Where-Object { -not $_.ProtectedFromAccidentalDeletion } |
    Select-Object DistinguishedName
```

## Move an OU

Turn protection off, move it, then turn it back on. The DN is different after the move.

```powershell
Set-ADOrganizationalUnit 'OU=Interns,OU=Staff,DC=example,DC=com' -ProtectedFromAccidentalDeletion $false
Move-ADObject 'OU=Interns,OU=Staff,DC=example,DC=com' -TargetPath 'OU=HR,DC=example,DC=com'
Set-ADOrganizationalUnit 'OU=Interns,OU=HR,DC=example,DC=com' -ProtectedFromAccidentalDeletion $true
```

Everything inside moves too, and may pick up different Group Policy settings and different managers.

## Delete an OU

Move out anything you want to keep, then:

```powershell
$ou = 'OU=Interns,OU=Staff,DC=example,DC=com'
Get-ADObject -Filter * -SearchBase $ou      # should list only the OU itself
Set-ADOrganizationalUnit $ou -ProtectedFromAccidentalDeletion $false
Remove-ADOrganizationalUnit $ou
```

> 🛑 **Be very careful with `-Recursive`.** It deletes the OU and everything inside, including users, computers and child OUs that have deletion protection turned on.

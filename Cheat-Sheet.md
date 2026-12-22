Just the commands. Names such as `jsmith` are [examples](Home#names-used-in-the-examples). Add `-WhatIf` to anything marked ✏️ to preview it.

## Find

```powershell
Get-ADUser jsmith                                    # by username
Get-ADUser jsmith -Properties *                      # everything about one user
Get-ADUser -Filter 'Name -like "*Smith*"'            # by part of a name
Get-ADUser -Filter 'Department -eq "IT"'             # by any property
Get-ADUser -Filter * -SearchBase 'OU=Staff,DC=example,DC=com'   # in one OU
Get-ADComputer PC-012                                # a computer
Get-ADGroup -Filter 'Name -like "App-*"'             # groups by name
Get-ADOrganizationalUnit -Filter *                   # all OUs
```

## Find problems

```powershell
Search-ADAccount -LockedOut
Search-ADAccount -AccountDisabled
Search-ADAccount -PasswordExpired
Search-ADAccount -AccountInactive -TimeSpan 90.00:00:00
```

## Users ✏️

```powershell
Unlock-ADAccount jsmith
Set-ADAccountPassword jsmith -Reset -NewPassword (Read-Host 'New password' -AsSecureString)
Set-ADUser jsmith -ChangePasswordAtLogon $true
Set-ADUser jsmith -Title 'Team Lead' -Department 'IT'
Disable-ADAccount jsmith
Enable-ADAccount jsmith
Set-ADAccountExpiration jsmith -DateTime '2027-07-01'   # last day is June 30
Clear-ADAccountExpiration jsmith
```

[Creating a user](User-Account-Administration#create-a-user) needs more settings.

## Groups

```powershell
Get-ADGroupMember 'App-Users'                        # who is in it
Get-ADGroupMember 'App-Users' -Recursive             # including nested groups
Get-ADPrincipalGroupMembership jsmith                # what someone is in
Add-ADGroupMember 'App-Users' -Members jsmith        # ✏️
Remove-ADGroupMember 'App-Users' -Members jsmith     # ✏️
```

## Computers ✏️

```powershell
Set-ADComputer PC-012 -Description 'Front desk'
Disable-ADAccount 'PC-012$'                          # note the $
Remove-ADComputer PC-012
```

## Move and delete ✏️

```powershell
Get-ADUser jsmith | Move-ADObject -TargetPath 'OU=Sales,DC=example,DC=com'
Remove-ADUser jsmith
```

## My domain

```powershell
Get-ADDomain
Get-ADDefaultDomainPasswordPolicy
Get-ADDomainController -Filter *
```

## Useful endings

```powershell
Get-ADUser jsmith | Format-List                                     # one property per line
Get-ADUser -Filter * | Select-Object Name, Enabled                  # pick columns
Get-ADUser -Filter * | Sort-Object Name                             # sort
Get-ADUser -Filter * | Export-Csv .\users.csv -NoTypeInformation    # open in Excel
```

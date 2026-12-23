Commands only, grouped by task. The section links lead to full explanations. Replace the [example names](Home#names-used-in-the-examples) with your own, and add `-WhatIf` to any command that makes changes in order to preview it.

## Find objects

[Full explanation](Finding-Objects)

```powershell
Get-ADUser -Identity jsmith                          # one user, by username
Get-ADUser -Identity jsmith -Properties *            # one user, all properties
Get-ADUser -Filter 'Name -like "*Smith*"'            # by part of a name
Get-ADUser -Filter 'Department -eq "IT"'             # by an exact value
Get-ADUser -Filter * -SearchBase 'OU=Staff,DC=example,DC=com'   # all users in an OU
Get-ADComputer -Identity PC-012                      # one computer
Get-ADGroup -Filter 'Name -like "App-*"'             # groups, by name
Get-ADOrganizationalUnit -Filter *                   # all OUs
```

## Find accounts by status

[Full explanation](Finding-Objects#find-accounts-by-status)

```powershell
Search-ADAccount -LockedOut                                  # locked
Search-ADAccount -AccountDisabled                            # disabled
Search-ADAccount -PasswordExpired                            # password expired
Search-ADAccount -AccountInactive -TimeSpan 90.00:00:00      # unused for 90 days
```

## Manage users

[Full explanation](User-Account-Administration). To create a user, see [this example](User-Account-Administration#create-a-user).

```powershell
Unlock-ADAccount -Identity jsmith                                      # clear a lockout
Set-ADAccountPassword -Identity jsmith -Reset -NewPassword (Read-Host -Prompt 'New password' -AsSecureString)
Set-ADUser -Identity jsmith -ChangePasswordAtLogon $true               # require a new password
Set-ADUser -Identity jsmith -Title 'Team Lead' -Department 'IT'        # edit details
Disable-ADAccount -Identity jsmith                                     # prevent sign-in
Enable-ADAccount -Identity jsmith                                      # allow sign-in
Set-ADAccountExpiration -Identity jsmith -DateTime '2027-07-01'        # last day of access: June 30
Clear-ADAccountExpiration -Identity jsmith                             # remove the expiration date
```

## Manage groups

[Full explanation](Group-Administration-and-Membership)

```powershell
Get-ADGroupMember -Identity 'App-Users'                        # direct members
Get-ADGroupMember -Identity 'App-Users' -Recursive             # includes nested groups
Get-ADPrincipalGroupMembership -Identity jsmith                # groups of a user
Add-ADGroupMember -Identity 'App-Users' -Members jsmith        # add a member
Remove-ADGroupMember -Identity 'App-Users' -Members jsmith     # remove a member
```

## Manage computers

[Full explanation](Computer-Account-Administration)

```powershell
Set-ADComputer -Identity PC-012 -Description 'Front desk'      # edit the description
Disable-ADAccount -Identity 'PC-012$'                          # the $ is required here
Remove-ADComputer -Identity PC-012                             # delete the account
```

## Move and delete

[Full explanation](Moving-and-Deleting-AD-Objects)

```powershell
Get-ADUser -Identity jsmith | Move-ADObject -TargetPath 'OU=Sales,DC=example,DC=com'   # move
Remove-ADUser -Identity jsmith                                                         # delete
```

## View domain information

[Full explanation](Your-Environment)

```powershell
Get-ADDomain                          # domain name and default locations
Get-ADDefaultDomainPasswordPolicy     # password and lockout rules
Get-ADDomainController -Filter *      # all domain controllers
```

## Format the output

[Full explanation](Syntax-Reference#commands-that-format-or-export-results)

```powershell
Get-ADUser -Identity jsmith | Format-List                                 # one property per line
Get-ADUser -Filter * | Select-Object -Property Name, Enabled              # chosen columns
Get-ADUser -Filter * | Sort-Object -Property Name                         # sorted
Get-ADUser -Filter * | Export-Csv -Path .\users.csv -NoTypeInformation    # spreadsheet
```

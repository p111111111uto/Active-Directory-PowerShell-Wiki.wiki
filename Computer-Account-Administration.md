Every PC and server joined to the domain has its own account in AD. These commands change that account and never touch the machine itself.

> ⚠️ **The `$` rule.** A computer's real account name ends in `$`, as in `PC-012$`.
>
> - Commands with **Computer** in the name (`Get-ADComputer`, `Set-ADComputer`) work without it.
> - Shared commands (`Disable-ADAccount`, `Add-ADGroupMember`) need it.
>
> Use single quotes: `'PC-012$'`.

## Look up a computer

```powershell
Get-ADComputer PC-012 -Properties OperatingSystem, LastLogonDate, Description
```

Find several:

```powershell
Get-ADComputer -Filter 'Name -like "PC-*"'
Get-ADComputer -Filter 'OperatingSystem -like "*Server*"' -Properties OperatingSystem
Search-ADAccount -AccountInactive -TimeSpan 90.00:00:00 -ComputersOnly
```

A laptop that has been in a drawer or off the network looks inactive too, so check before removing anything from that last list.

## Create one ahead of time

Joining a PC to the domain normally creates its account. Create it yourself first if you want the PC to start in the right OU:

```powershell
$newComputer = @{
    Name           = 'PC-012'
    SamAccountName = 'PC-012$'
    Path           = 'OU=Workstations,DC=example,DC=com'
    Description    = 'Front desk'
}
New-ADComputer @newComputer
```

The PC must be given exactly this name when it joins. The person joining it also needs rights over the existing account, so ask how your organization handles that.

## Edit the description

```powershell
Set-ADComputer PC-012 -Description 'Front desk, replaced Jan 2027'
```

## Disable or enable

```powershell
Disable-ADAccount 'PC-012$'
Enable-ADAccount 'PC-012$'
```

People can't sign in to a disabled computer with their domain accounts while it's connected to the network.

## Move to another OU

```powershell
Get-ADComputer PC-012 | Move-ADObject -TargetPath 'OU=Retired,DC=example,DC=com'
```

A different OU can mean different Group Policy settings the next time the PC refreshes them.

## Delete

```powershell
Remove-ADComputer PC-012
```

If that PC is still in use, domain sign-ins on it will break until it's joined again.

> ⚠️ **"Can perform the requested operation only on a leaf object"** means something is stored under the computer, often its **BitLocker recovery keys**. Deleting them could leave you unable to unlock the drive. Save any keys you need, then:
>
> ```powershell
> Get-ADComputer PC-012 | Remove-ADObject -Recursive
> ```

## "The trust relationship failed"

The PC and AD no longer agree on the computer's password. You usually don't need to delete the account. Sign in to the **PC itself** with a local admin account, open Windows PowerShell as Administrator, and run:

```powershell
Test-ComputerSecureChannel -Repair -Credential (Get-Credential)
```

Enter a domain account that is allowed to reset the computer.

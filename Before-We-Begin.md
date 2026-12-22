AD commands come from a module named `ActiveDirectory`. Check whether you already have it:

```powershell
Get-Module -ListAvailable ActiveDirectory
```

If it's installed, you'll see something like this:

![PowerShell listing the ActiveDirectory module, version 1.0.1.0](images/module-check.png)

If nothing comes back, install it.

## Install the module

Open PowerShell **as Administrator** for this step.

**Windows 10 or 11** (Pro, Enterprise or Education; Home isn't supported):

```powershell
Add-WindowsCapability -Online -Name 'Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0'
```

**Windows Server:**

```powershell
Install-WindowsFeature RSAT-AD-PowerShell
```

On a work computer, IT may block the install or handle it through a software portal. Error `0x800f0950` usually means the PC couldn't download it from Windows Update.

## Check that it can reach AD

```powershell
Get-ADDomain | Select-Object DNSRoot, DistinguishedName
```

If you see your domain's name, you're ready. The module loads itself the first time you use one of its commands, so `Import-Module` isn't needed.

If you get an error, see [Troubleshooting](Troubleshooting).

## Do I need to be an admin?

| To do this | You need |
|---|---|
| Install the module | Local admin on your PC |
| Look things up | Usually just a normal domain account |
| Change things | Rights in AD, given to you by whoever runs it |

Running PowerShell as Administrator gives you power over your PC. It gives you no extra rights in AD.

If your workplace gave you a separate admin account, add `-Credential` to use it for one command:

```powershell
$admin = Get-Credential
Get-ADUser jsmith -Credential $admin
```

Next: [Basic command structure](Basic-Command-Structure)

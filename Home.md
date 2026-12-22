A plain-language reference for managing Active Directory from PowerShell. Look up the task, copy the command, swap in your own names.

## I need to...

| Task | Command | Details |
|---|---|---|
| 🔍 Look someone up | `Get-ADUser jsmith` | [Finding objects](Finding-Objects) |
| 🔓 Unlock an account | `Unlock-ADAccount jsmith` | [Users](User-Account-Administration#unlock-an-account) |
| 🔑 Reset a password | `Set-ADAccountPassword` | [Users](User-Account-Administration#reset-a-password) |
| 👤 Create a user | `New-ADUser` | [Users](User-Account-Administration#create-a-user) |
| 🚪 Disable someone who left | `Disable-ADAccount jsmith` | [Users](User-Account-Administration#disable-or-enable-an-account) |
| 👥 Add someone to a group | `Add-ADGroupMember 'App-Users' -Members jsmith` | [Groups](Group-Administration-and-Membership#add-or-remove-members) |
| 💻 Manage a computer account | `Get-ADComputer PC-012` | [Computers](Computer-Account-Administration) |
| 📁 Create or change an OU | `New-ADOrganizationalUnit` | [OUs](Organizational-Unit-Administration) |
| 📦 Move, delete or restore something | `Move-ADObject` | [Moving and deleting](Moving-and-Deleting-AD-Objects) |
| 🚑 Make sense of an error | | [Troubleshooting](Troubleshooting) |

Already know what you're doing and just forgot the syntax? Use the **[cheat sheet](Cheat-Sheet)**.

## New to AD? Read these in order

1. [Active Directory basics](Active-Directory-Basics): domains, OUs and those long `CN=...` names
2. [Before we begin](Before-We-Begin): install the module and check that it works
3. [Basic command structure](Basic-Command-Structure): how to read any AD command
4. [Your environment](Your-Environment): what to swap out in the examples
5. [Finding objects](Finding-Objects): safe practice, since searching changes nothing
6. [Making changes safely](Making-Changes-Safely): read this before your first change

## Names used in the examples

Every page uses the same made-up company, so anything below is yours to replace.

| Example | Stands for |
|---|---|
| `example.com`, `DC=example,DC=com` | The domain |
| `jsmith` | Jane Smith's username |
| `App-Users` | A group |
| `PC-012` | A computer |
| `OU=Staff,DC=example,DC=com` | The OU that holds user accounts |
| `DC01` | A domain controller |

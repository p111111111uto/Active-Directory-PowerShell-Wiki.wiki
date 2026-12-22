AD commands all follow the same pattern. Once you can read one, you can read the rest.

```text
Get-ADUser   -Identity jsmith   -Properties Title
└ command    └ which one        └ what else to show
```

## The name tells you what it does

Command names are a **verb**, a dash, then a **noun**. Mix and match, and you can often guess the one you need.

| Verb | Does | Example |
|---|---|---|
| `Get` | Looks something up | `Get-ADComputer` |
| `Search` | Finds accounts by condition, such as locked out | `Search-ADAccount` |
| `New` | Creates | `New-ADGroup` |
| `Set` | Changes | `Set-ADUser` |
| `Add` / `Remove` | Adds or removes group members. `Remove` also deletes objects | `Add-ADGroupMember` |
| `Enable` / `Disable` / `Unlock` | Changes whether an account can sign in | `Unlock-ADAccount` |
| `Move` | Puts an object in another OU | `Move-ADObject` |

`Get` and `Search` only read. Everything else changes AD.

## Shortcuts you'll see

`-Identity` can be left out, because the first value is assumed to be the identity. These are the same:

```powershell
Get-ADUser -Identity jsmith
Get-ADUser jsmith
```

The **pipe** (`|`) hands the result of one command to the next:

```powershell
Get-ADUser jsmith | Select-Object Name, Enabled
```

## Long commands

A command with many settings is easier to read as a list. Put the settings in `@{ }`, then pass them with `@` in place of `$`:

```powershell
$changes = @{
    Identity   = 'jsmith'
    Title      = 'Systems Administrator'
    Department = 'IT'
}
Set-ADUser @changes
```

That is the same as `Set-ADUser -Identity jsmith -Title 'Systems Administrator' -Department 'IT'`. It's called *splatting*, and this wiki uses it for anything long.

## Quotes

| Write | When |
|---|---|
| `jsmith` | No spaces or symbols |
| `'App Users'` | There are spaces, commas or a `$` in the value |
| `"Hello $name"` | You want PowerShell to fill in a variable |

## Look it up without leaving PowerShell

```powershell
Get-Command -Module ActiveDirectory -Name *Group*   # which commands mention groups?
Get-Command Set-ADUser -Syntax                      # what can this one take?
Get-Help Set-ADUser -Examples                       # show me examples
```

If help looks bare, run `Update-Help -Module ActiveDirectory` as Administrator once.

Next: [Your environment](Your-Environment)

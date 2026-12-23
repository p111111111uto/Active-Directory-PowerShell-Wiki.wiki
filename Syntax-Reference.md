This page explains the symbols that appear in PowerShell commands. Use the browser's search (Ctrl+F) to find a specific one.

## Symbols

| Symbol | Name | Meaning | Example |
|---|---|---|---|
| `-` | Dash | Begins a parameter or an operator | `-Identity`, `-eq` |
| `$` | Dollar sign | Begins a variable name | `$users` |
| `=` | Equals sign | Stores a value. It does not compare values; `-eq` does | `$dept = 'IT'` |
| `\|` | Pipe | Sends the result to the next command | `Get-ADUser ... \| Format-List` |
| `,` | Comma | Separates several values | `Title, Department` |
| `.` | Dot | Reads one property of a result | `$user.Title` |
| `( )` | Parentheses | Runs the contents first | `(Get-ADDomain).DNSRoot` |
| `{ }` | Braces | Contains a block of code to run for each object | `Where-Object { $_.Enabled }` |
| `@{ }` | Hashtable | A list of names paired with values | `@{ Title = 'Team Lead' }` |
| `@name` | Splat | Passes a stored hashtable as parameters | `Set-ADUser @changes` |
| `#` | Comment | PowerShell ignores the rest of the line | `# a note` |
| `*` | Wildcard | Any characters, or everything. See [below](#the-asterisk) | `'*Smith*'` |
| `` ` `` | Backtick | At the end of a line, continues the command on the next line | Common in other guides. This wiki uses splatting instead |
| `.\` | Current folder | The folder in which PowerShell is working | `.\users.csv` |

## Quotation marks

| Form | Behavior | Example |
|---|---|---|
| None | Suitable for simple values without spaces or symbols | `jsmith` |
| Single `' '` | The text is used exactly as written | `'PC-012$'` |
| Double `" "` | Variables inside are replaced with their values | `"Department is $dept"` |

DNs require quotation marks because they contain commas, which PowerShell would otherwise treat as separators.

## Built-in values

| Value | Meaning |
|---|---|
| `$true`, `$false` | Yes and no |
| `$null` | No value |
| `$_` | The object currently being processed in the pipeline |
| `$Error[0]` | The most recent error. `[0]` selects the first item, because counting begins at zero |

## Operators

Used in `-Filter` and in `Where-Object`.

| Operator | Stands for | True when |
|---|---|---|
| `-eq` | equal | The values match |
| `-ne` | not equal | The values differ |
| `-like` | like | The value matches a pattern containing `*` |
| `-notlike` | not like | The value does not match the pattern |
| `-gt`, `-ge` | greater than, greater than or equal | The value is higher, or later for dates |
| `-lt`, `-le` | less than, less than or equal | The value is lower, or earlier for dates |
| `-and` | and | Both conditions are true |
| `-or` | or | At least one condition is true |
| `-not` | not | The condition is false |

## The asterisk

The meaning of `*` depends on its location.

| Location | Meaning |
|---|---|
| `-Filter *` | Every object |
| `-Properties *` | Every property of each object |
| `'Smith*'` | Begins with "Smith" |
| `'*Smith'` | Ends with "Smith" |
| `'*Smith*'` | Contains "Smith" |

In a filter, `*` acts as a wildcard only with `-like` and `-notlike`. Do not use it with `-eq`.

## Time spans

`-TimeSpan` takes a length of time in the format `days.hours:minutes:seconds`.

| Value | Length |
|---|---|
| `90.00:00:00` | 90 days |
| `14.00:00:00` | 14 days |
| `0.12:00:00` | 12 hours |

## Commands that format or export results

These are general PowerShell commands. They work with the output of any AD command and do not change AD.

| Command | Purpose |
|---|---|
| `Select-Object` | Keeps only the chosen properties |
| `Where-Object` | Keeps only the objects that meet a condition |
| `Sort-Object` | Sorts the results |
| `Format-List` | Displays one property per line |
| `Format-Table` | Displays the results in columns |
| `Export-Csv` | Saves the results to a spreadsheet file |
| `Export-Clixml` | Saves the results to a file that PowerShell can read back in full |

Use the `Format-` commands last and for display only. They convert objects to screen layout, so exporting or changing the result afterward does not work.

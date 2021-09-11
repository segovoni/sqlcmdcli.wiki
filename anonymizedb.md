### anonymizedb (anondb)

Anonymize all text columns longer than two characters!

`sqlcmdcli.exe anonymizedb {options} [flags]`

`sqlcmdcli.exe anondb {options} [flags]`

#### Options

`-servername: (-s:)` SQL Server instance name

`-databasename: (-d:)` Database name

`-username: (-u:)` SQL Server username

`-password: (-p:)` Password

#### Options inherited from parent commands

`-help` Shows help for the command

#### Flags

`-verbose` Shows details about the results of running

#### Examples

`sqlcmdcli.exe anonymizedb -servername:BEER -databasename:WideWorldImporters -username:YourUserName -password:YourPassword -verbose`

`sqlcmdcli.exe anondb -s:BEER -d:WideWorldImporters -u:YourUserName -p:YourPassword`
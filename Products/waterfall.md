### URLs
WF-600 Console - https://xxx.xxx.xxx.xxx:9000
WF-600 Console config - https://xxx.xxx.xxx.xxx:9000/console
WF-600 Config - https://xxx.xxx.xxx.xxx/Wf/Ds/Tx

### Default Administrator/user Password
qwER12#

### Streams
Between the TX and RX, the Connector ID's must match between streams, links, etc

### Access Screen cap
https://xxx.xxx.xxx.xxx:8007/video.cgi


### Grant Rights to Restart Services Without Admin
```
Get-Service | Where {$_.DisplayName -like "Waterfall*"} | Add-AccessControlEntry -ServiceAccessRights Start,Stop -Principal [Group Name] 
```
Note: Add-AccessControlEntry is not a built in commandlet but it can be obtained here: https://github.com/rohnedwards/PowerShellAccessControl

# Service Management
## Stop Waterfall Services
Get-Service | Where {$_.DisplayName -like 'Waterfall*' -or $_.DisplayName -like 'a-node*' -or $_.DisplayName -like 'Apache2.4' } | %{$_ | Stop-Service -Force -NoWait}

## Disable and Stop waterfall Services
Get-Service | Where {$_.DisplayName -like 'Waterfall*' -or $_.DisplayName -like 'a-node*' -or $_.DisplayName -like 'Apache2.4' } | %{$_|Set-Service -StartupType Disabled; $_|Stop-Service -Force -NoWait}


## Set Waterfall Services other than Filter Services to Automatic startup. Set Filters to Manual
Get-Service | Where { ($_.DisplayName -like 'Waterfall*' -and $_.DisplayName -notlike 'Waterfall Filter*') -or $_.DisplayName -like 'a-node*' -or $_.DisplayName -like 'Apache2.4' } | %{$_|Set-Service -StartupType Automatic}
Get-Service | Where { $_.DisplayName -like 'Waterfall Filter*' } | %{$_|Set-Service -StartupType Manual}


## Start up Waterfall Services in order
Get-Service | Where { ($_.DisplayName -like 'Waterfall Watchdog') } | %{$_|Stop-Service -Force -NoWait}
Get-Service | Where { ($_.DisplayName -like 'Waterfall*' -and $_.DisplayName -notlike 'Waterfall Filter*' -and $_.DisplayName -notlike 'Waterfall Watchdog') -or $_.DisplayName -like 'a-node*' -or $_.DisplayName -like 'Apache2.4' } | %{$_|Start-Service}
Get-Service | Where { ($_.DisplayName -like 'Waterfall Watchdog') } | %{$_|Start-Service}


# Uninstalling
## If a process ID is holding Waterfall from uninstalling...
```Get-Process -Id 692 | Stop-Process```
 
 
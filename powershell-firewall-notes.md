# PowerShell Firewall Notes

Notes on managing Windows Firewall with PowerShell from CIS 350. All of these need an elevated (admin) PowerShell window or they throw an access denied error.

## Checking firewall status

```powershell
Get-NetFirewallProfile
```

This shows the status of all three profiles: Domain, Private, Public. Each one can be enabled or disabled independently.

To check just one:
```powershell
Get-NetFirewallProfile -Profile Public
```

## Listing existing rules

```powershell
Get-NetFirewallRule | Format-Table Name, DisplayName, Enabled, Direction, Action
```

There are a LOT of rules by default. Filter it down:
```powershell
Get-NetFirewallRule -Direction Inbound -Enabled True
```

To find a specific rule by name:
```powershell
Get-NetFirewallRule -DisplayName "*Remote Desktop*"
```

## Creating a new rule

Basic inbound allow rule:
```powershell
New-NetFirewallRule -DisplayName "Allow SSH" -Direction Inbound -Protocol TCP -LocalPort 22 -Action Allow
```

Block outbound traffic on a port:
```powershell
New-NetFirewallRule -DisplayName "Block Telnet Out" -Direction Outbound -Protocol TCP -RemotePort 23 -Action Block
```

## Modifying rules

Enable or disable:
```powershell
Set-NetFirewallRule -DisplayName "Allow SSH" -Enabled False
```

Change the action:
```powershell
Set-NetFirewallRule -DisplayName "Allow SSH" -Action Block
```

## Removing rules

```powershell
Remove-NetFirewallRule -DisplayName "Allow SSH"
```

## Enabling / disabling profiles

Turn off the firewall for Public profile (don't do this in production obviously):
```powershell
Set-NetFirewallProfile -Profile Public -Enabled False
```

Turn it back on:
```powershell
Set-NetFirewallProfile -Profile Public -Enabled True
```

## Mistakes I made

- Direction matters. Inbound = traffic coming TO your machine, Outbound = traffic leaving. I mixed these up more than once
- The three profiles (Domain, Private, Public) apply based on what network you're on. A rule on Public won't do anything if you're on a Domain network
- `-Enabled True` doesn't mean the rule is allowing traffic  -  it just means the rule is active. `-Action` (Allow/Block) is what matters. confusing naming tbh
- You can scope rules to specific remote IPs with `-RemoteAddress`. good for only letting certain machines connect
- Always double check your rules after creating them. I messed up the direction on one and locked myself out of RDP during a lab lmao

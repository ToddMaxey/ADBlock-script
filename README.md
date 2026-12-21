# DNS-based ad blocking on Windows

Download **ADBlock.ps1** from the [v1.0 release assets](https://github.com/ToddMaxey/ADBlock-script/releases/tag/v1.0). The PowerShell script uses `Add-DnsClientNrptRule` to add entries to the Windows Name Resolution Policy Table (NRPT). The release notes identify [d3ward’s ad-blocking test](https://d3ward.github.io/toolz/adblock.html) as the source of the original HOSTS list.

## What DNS policy can change

A DNS policy applies to names that the Windows DNS client resolves. Multiple applications may use the same name, so a change intended for a browser can also affect another application or a VPN connection. A DNS rule cannot selectively hide an advertisement and preserve a page when both use the same hostname.

Inspect the actual namespaces and rule settings in the downloaded release before running it. The source list can change over time. The test page provides a useful comparison before and after a change, but its score alone cannot establish that unrelated sites still work.

## Establish a baseline

Use an elevated Windows PowerShell session on a test machine. First review the configured rules and effective policy. These commands only query the current configuration.

```powershell
Get-DnsClientNrptRule
Get-DnsClientNrptPolicy -Effective
```

Save the output locally, including each rule’s `Name`, namespace and settings. Check the same machine with its normal VPN and policy configuration. If an organization manages the device, establish which policy owns any overlapping namespaces.

## Test and reverse the change

1. Choose a listed hostname, an unrelated hostname and an application the user depends on. Record the initial DNS and application results.
2. Run the reviewed release on the test machine. Repeat the policy queries and identify the new rule names by comparing the results with the baseline.
3. Repeat the same user tasks. If a page fails, inspect the specific failed request and its effective policy. An application that uses its own resolver can behave differently.
4. To reverse the change, use `Remove-DnsClientNrptRule` with the exact `-Name` of each confirmed new local rule. Preview the selection with `-WhatIf` first. Preserve all pre-existing entries. If a managed policy supplies the rule, work with the policy owner.
5. Compare the resulting policy with the baseline and retest both the target names and unrelated applications. Deleting the downloaded script alone leaves any installed policy entries in place.

## Microsoft references

- [Add a DNS client NRPT rule](https://learn.microsoft.com/en-us/powershell/module/dnsclient/add-dnsclientnrptrule)
- [Inspect configured rules](https://learn.microsoft.com/en-us/powershell/module/dnsclient/get-dnsclientnrptrule) and [effective policy](https://learn.microsoft.com/en-us/powershell/module/dnsclient/get-dnsclientnrptpolicy)
- [Remove a named rule](https://learn.microsoft.com/en-us/powershell/module/dnsclient/remove-dnsclientnrptrule?view=windowsserver2025-ps)

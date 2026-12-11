# Splunk Threat-Hunting Query Library

All queries are starting points. Confirm indexes, sourcetypes, fields, time normalization and retention before use.

## HUNT-01 — Rare process execution by host
```spl
index=endpoint sourcetype=XmlWinEventLog:Microsoft-Windows-Sysmon/Operational EventCode=1
| stats count dc(host) as host_count values(host) as observed_hosts
  by Image
| where host_count <= 2
| sort count
```
**Use:** Surface low-prevalence process images.  
**Caution:** Rare does not mean malicious; software inventory and signer context are essential.

## HUNT-02 — Administrative logon source/target pairs
```spl
index=windows sourcetype=WinEventLog:Security EventCode=4624
| where LogonType IN (3, 10)
| stats count dc(TargetUserName) as account_count
        values(TargetUserName) as accounts
        values(host) as target_hosts
  by IpAddress
| where account_count >= 5
| sort - account_count
```
**Use:** Identify source addresses associated with access to multiple accounts.  
**Caution:** Shared management servers, VPN concentrators and NAT can create expected clusters.

## HUNT-03 — New service installation review
```spl
index=windows EventCode=7045
| stats count values(ImagePath) as image_paths
        values(ServiceName) as services values(host) as hosts
  by AccountName
| sort - count
```
**Use:** Find service installations by account.  
**Caution:** Confirm the source log and field extraction; Event 7045 is typically a System event.

## HUNT-04 — Failed authentication concentration
```spl
index=windows sourcetype=WinEventLog:Security EventCode=4625
| bin _time span=10m
| stats count dc(TargetUserName) as targeted_accounts
        values(TargetUserName) as accounts
  by IpAddress host _time
| where count >= 20
| sort - count
```
**Use:** Identify concentrated authentication failures.  
**Caution:** Validate scanners, misconfigured services, NAT and lockout policies.

## HUNT-05 — Office process spawning script interpreters
```spl
index=endpoint sourcetype=XmlWinEventLog:Microsoft-Windows-Sysmon/Operational EventCode=1
| where match(lower(ParentImage), "winword|excel|powerpnt|outlook")
    AND match(lower(Image), "powershell|wscript|cscript|mshta|cmd")
| table _time host User ParentImage Image CommandLine
| sort - _time
```
**Use:** Review potentially suspicious Office-to-script process chains.  
**Caution:** Validate legitimate macros, add-ins, automation and software workflows.

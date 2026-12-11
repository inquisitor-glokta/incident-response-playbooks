# Splunk — Account Compromise Detections

## SPL-AD-01: Successful logon after repeated failures
**Purpose:** Identify a successful authentication following multiple failures for the same account and source.

```spl
index=windows sourcetype=WinEventLog:Security (EventCode=4624 OR EventCode=4625)
| eval account=lower(coalesce(TargetUserName, user))
| eval source_ip=coalesce(IpAddress, src_ip)
| stats count(eval(EventCode=4625)) as failures
        count(eval(EventCode=4624)) as successes
        min(_time) as first_seen max(_time) as last_seen
        values(LogonType) as logon_types values(host) as target_hosts
  by account source_ip
| where failures >= 5 AND successes >= 1
| convert ctime(first_seen) ctime(last_seen)
| sort - failures
```

**Triage:** Review raw event order and timestamps; identify source host, logon type, account privilege, MFA/VPN context and whether the source is a scanner, proxy or shared NAT.

**Limitations:** Aggregation alone does not prove success occurred after failures. For strict sequencing, use event-level streamstats or a correlation search with a bounded time window.

## SPL-AD-02: Privileged group membership changes
**Purpose:** Review events commonly associated with security-enabled group membership changes.

```spl
index=windows sourcetype=WinEventLog:Security
(EventCode=4728 OR EventCode=4732 OR EventCode=4756 OR EventCode=4729 OR EventCode=4733 OR EventCode=4757)
| table _time host EventCode SubjectUserName MemberName TargetUserName GroupName
| sort - _time
```

**Triage:** Verify actor authorization, target group sensitivity, change ticket, account ownership and subsequent privileged logons.

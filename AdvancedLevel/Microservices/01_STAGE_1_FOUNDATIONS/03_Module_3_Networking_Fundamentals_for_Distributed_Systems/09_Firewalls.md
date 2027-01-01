# Firewalls

> **Firewalls** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
A firewall is a rule-based gate that allows or blocks network traffic based on source, destination, port, and protocol. Think of it as a bouncer checking IDs at the boundary between trusted and untrusted networks.

## Why you care
Firewalls are the first line of defense for microservices. A default-deny rule with only explicit allow-lists limits blast radius when one workload is compromised.

## How it works, step by step
1. Define zones: public internet, DMZ, app subnet, data subnet.
2. Write default-deny rules, then add the minimum allowed flows.
3. **Stateless** firewalls check each packet against rules independently (e.g. NACLs).
4. **Stateful** firewalls track connection state and automatically allow replies (e.g. security groups).
5. Evaluate rules in order or as a set; log denies for auditing.

## Picture the flow
```text
Packet -> Zone check -> Rule match (allow/deny) -> State check if stateful
       -> Allow: forward | Deny: drop + log
```

## A concrete example
A security group allows inbound `443` only from the ALB's security group, and outbound `5432` only to the DB group. Everything else is denied, so a compromised app cannot scan the VPC.

## Common mistakes
- Leaving broad `0.0.0.0/0` inbound rules on SSH or databases.
- Confusing stateless NACLs (need explicit reply rules) with stateful security groups.
- Allowing all egress with no egress control or logging.

## What to watch (metrics)
- Denied connection counts and rule-hit counts.
- Number of overly broad rules (`0.0.0.0/0`) in audits.

## 30-second interview answer
"A firewall filters traffic by explicit allow/deny rules at a trust boundary. Stateful firewalls remember connections and permit replies automatically; stateless ones evaluate every packet independently. I default to deny and allow only required ports between specific security groups."

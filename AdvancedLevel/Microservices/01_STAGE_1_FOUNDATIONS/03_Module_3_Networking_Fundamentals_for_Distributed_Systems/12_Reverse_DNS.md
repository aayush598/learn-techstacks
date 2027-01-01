# Reverse DNS

> **Reverse DNS** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Reverse DNS (rDNS) does the opposite of normal DNS: given an IP address, it returns a hostname using PTR records. It answers "who owns this IP?" instead of "what IP is this name?"

## Why you care
Mail servers use rDNS to reject spam, logging and security tools turn IPs into readable hostnames, and compliance checks verify that an IP belongs to your domain. Missing or mismatched PTR records cause mail rejection and noisy alerts.

## How it works, step by step
1. Reverse lookup queries the special `in-addr.arpa` domain for IPv4 (or `ip6.arpa` for IPv6).
2. The IPv4 octets are reversed: IP `54.20.1.5` → `5.1.20.54.in-addr.arpa`.
3. That name has a PTR record pointing to a hostname, e.g. `mail.shop.com`.
4. Forward-confirmed reverse DNS (FCrDNS) checks that the hostname resolves back to the original IP.

## Picture the flow
```text
IP 54.20.1.5 -> 5.1.20.54.in-addr.arpa PTR -> mail.shop.com
             -> forward A(mail.shop.com) == 54.20.1.5 ? (FCrDNS)
```

## A concrete example
An SMTP server receiving mail from `54.20.1.5` looks up its PTR, sees `mail.shop.com`, then confirms `mail.shop.com` resolves to `54.20.1.5`. If they do not match, the mail may be marked as spam.

## Common mistakes
- Setting PTR records in your own DNS zone instead of the IP owner's (ISP/cloud) zone.
- Having PTR and forward A records disagree, breaking FCrDNS.
- Assuming cloud elastic IPs give you PTR control without configuring it.

## What to watch (metrics)
- Percentage of owned IPs with valid PTR and matching FCrDNS.
- Mail bounce rates tied to rDNS failures.

## 30-second interview answer
"Reverse DNS maps an IP back to a hostname through PTR records under `in-addr.arpa` (or `ip6.arpa`), managed by the IP owner. Forward-confirmed rDNS verifies the hostname resolves back to the same IP, which matters for mail reputation, logging, and security."

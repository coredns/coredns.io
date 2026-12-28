+++
title = "carbolicacid"
description = "*carbolicacid* is a CoreDNS plugin for filtering poisoned DNS responses."
weight = 10
tags = [ "plugin", "carbolicacid" ]
categories = [ "plugin", "external" ]
date = "2026-12-28T00:00:00+00:00"
repo = "https://github.com/PtrBreak/CoreDNS-CarbolicAcid"
home = "https://github.com/PtrBreak/CoreDNS-CarbolicAcid/blob/main/README.md"
+++

## Description

The **CarbolicAcid** plugin intercepts DNS responses containing poisoned IP addresses and, depending on the configured response action, can prevent them from reaching downstream clients or entering the CoreDNS cache.

It supports four response actions: `drop`, `servfail`, `nxdomain`, and `bypass` (audit-only). Matching uses a dual-table model: an **allowList** takes priority over a **blockList**. If any A/AAAA record matches the allowList, the entire response is allowed; otherwise, the blockList is evaluated, and any match triggers the configured action.

CarbolicAcid is intentionally a pure IP-address filter. It does **not** validate DNSSEC, filter by domain/FQDN, or partially remove individual records — **one poisoned A/AAAA record poisons the entire response**.

> **⚠ Safety-critical zones:** Do **not** leave `localhost`, `localhost.localdomain`, or the server's own FQDN to be handled by the root zone `.`. Create dedicated zones for these names and do **not** enable `carbolicacid` in those zones. The root zone should be the place where CarbolicAcid filters poisoned responses. Relying only on `exclude` inside `.` is a fallback, not the recommended isolation.
>
> Misconfiguration can cause severe system instability. Always read the full README before deploying, especially the Windows-specific warnings.

## Syntax

~~~ txt
carbolicacid {
    preset [none|iana|allip] { exclude CIDR... }
    block  CIDR { exclude CIDR... }
    responses [drop|servfail|nxdomain|bypass]
}
~~~

Key rules:

- `preset iana` loads IANA special-use/reserved prefixes.
- `preset allip` blocks all IPv4/IPv6 by default; only `exclude` ranges are allowed. Without exclusions, **all A/AAAA responses are blocked**.
- `preset none` disables presets; use `block` to define blocks manually.
- Every `exclude` must be a subnet of its parent preset or `block`.
- `allowList` overrides `blockList`.

## Example

The following example separates safe, critical zones from the root zone. `localhost`, `localhost.localdomain`, and the server's own FQDN are handled by dedicated zones **without** `CarbolicAcid`. Only the root zone runs CarbolicAcid.

~~~ corefile
# 1. Safe, dedicated zones: do NOT enable CarbolicAcid here.

# Loopback and reverse zones.
localhost 0.in-addr.arpa 127.in-addr.arpa 255.in-addr.arpa {
    local
}

# Explicitly handle localhost.localdomain if you want to avoid relying
# on the local plugin's legacy localhost.<domain> behavior.
localhost.localdomain {
    hosts {
        127.0.0.1 localhost.localdomain
        ::1 localhost.localdomain
    }
}

# Replace with your actual server FQDN and a reachable address.
# Use a LAN address if this CoreDNS serves other clients.
# Use 127.0.0.1 / ::1 only if this CoreDNS is strictly for local use.
yourserver.fqdn {
    hosts {
        192.168.1.10 yourserver.fqdn
    }
    # Or just add the log plugin here to activate this zone.
    # Note: log does not provide an A/AAAA answer.
}

# 2. Root zone: only this zone runs CarbolicAcid.

. {
    forward . 1.1.1.1
    carbolicacid {
        preset iana
        responses nxdomain
    }
}
~~~

Replace `yourserver.fqdn` and `192.168.1.10` with the server's real FQDN and IP address. 

Do not use `preset allip` in this example: without carefully defined exclusions, it blocks every A/AAAA response. For full configuration details, safety warnings, and Windows/Linux-specific guidance, see the [README](https://github.com/PtrBreak/CoreDNS-CarbolicAcid/blob/main/README.md).

This example answers `yourserver.fqdn` locally. Queries for its subdomains are also caught by this zone and will not reach the root zone. If subdomains must be resolved by an internal DNS server, add `fallthrough` inside the `hosts` block and a `forward . <internal-DNS-IP>` plugin to this zone, and still do not enable `carbolicacid` here.

Any internal domain that legitimately resolves to private or special-use addresses should also have its own dedicated zone without carbolicacid.

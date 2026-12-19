# Firewall Policy Analysis with Batfish

Academic cybersecurity lab project (Lab 17) by Waqas Osman.

I designed a small segmented network (edge router, firewall, LAN router,
and a DMZ web server), wrote the firewall ACLs, and then used
[Batfish](https://www.batfish.org/) — an open-source network configuration
analysis tool — to formally verify that the policies actually do what I
intended, instead of just assuming the rules were correct.

## Topology

```
Internet / EDGE router (198.51.100.1/24, 203.0.113.1/30)
        |
   FIREWALL (ethernet2: 203.0.113.2/30)
        |--- ethernet0: 10.0.0.1/24 ---- LAN-RTR (10.0.0.254/24) -- LAN 10.0.0.0/24
        |--- ethernet1: 172.16.0.1/24 -- DMZ-SERVER (172.16.0.10) -- DMZ 172.16.0.0/24
```

## Firewall policy

**BLOCK_INBOUND** (applied inbound on the outside interface, ethernet2) —
anti-spoofing: traffic arriving from outside that claims to come from my
private ranges is dropped.

```
ip access-list BLOCK_INBOUND
 deny ip any 10.0.0.0/24
 deny ip any 172.16.0.0/24
 permit ip any any
```

**ALLOW_WEB** (applied inbound on the DMZ interface, ethernet1) — the DMZ
web server is reachable only on web ports, everything else is denied.

```
ip access-list ALLOW_WEB
 permit tcp any host 172.16.0.10 eq 80
 permit tcp any host 172.16.0.10 eq 443
 deny ip any any
```

## Verification with Batfish

Configs for all four devices were loaded into Batfish as a snapshot and
tested with reachability queries:

1. **Is the LAN protected?** Reachability from EDGE to 10.0.0.0/24 —
   traffic was blocked by the deny lines in BLOCK_INBOUND; the packet was
   dropped at the firewall interfaces (ethernet2/ethernet1), while routing
   itself was correct. That distinction matters: the drop was policy doing
   its job, not a routing failure.
2. **Can the public reach the DMZ web server?** Reachability from EDGE to
   172.16.0.10 on TCP/80 — permitted by ALLOW_WEB, as designed.
3. **Rule shadowing check** — no crucial rules were shadowed by earlier
   lines in either ACL.

I also hit and fixed configuration errors during the lab and documented
them in my lab notes; the final configs above are the corrected versions.

## What I learned

- Writing an ACL is easy; proving it behaves as intended is the real work.
  Batfish answers "can X reach Y" from the configs themselves, before
  anything is deployed.
- Order matters: specific permits first, deny-all last, and anti-spoofing
  denies on the outside interface before any permit.
- Segmentation only counts if it's verified: LAN unreachable from outside,
  DMZ reachable on 80/443 only.

## Resume line

Firewall Policy Analysis with Batfish (academic lab): designed a segmented
LAN/DMZ topology, authored anti-spoofing and DMZ web-only ACLs, and used
Batfish reachability analysis to verify LAN isolation, DMZ exposure, and
absence of shadowed rules.

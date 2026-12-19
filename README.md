# Firewall Policy Analysis with Batfish

This was Lab 17 from my cybersecurity coursework. I built a small segmented
network (edge router, firewall, LAN router, and a DMZ web server), wrote the
firewall ACLs myself, and then used [Batfish](https://www.batfish.org/) to
check that the rules actually do what I wanted them to do. Batfish reads the
device configs and answers reachability questions, so I could test the
policy before anything was ever deployed.

## Topology

```
Internet / EDGE router (198.51.100.1/24, 203.0.113.1/30)
        |
   FIREWALL (ethernet2: 203.0.113.2/30)
        |--- ethernet0: 10.0.0.1/24 ---- LAN-RTR (10.0.0.254/24) -- LAN 10.0.0.0/24
        |--- ethernet1: 172.16.0.1/24 -- DMZ-SERVER (172.16.0.10) -- DMZ 172.16.0.0/24
```

## The ACLs I wrote

BLOCK_INBOUND goes on the outside interface (ethernet2). It drops traffic
coming from outside that claims to be from my private ranges, which is
anti-spoofing.

```
ip access-list BLOCK_INBOUND
 deny ip any 10.0.0.0/24
 deny ip any 172.16.0.0/24
 permit ip any any
```

ALLOW_WEB goes on the DMZ interface (ethernet1). The web server should only
be reachable on ports 80 and 443, everything else gets denied.

```
ip access-list ALLOW_WEB
 permit tcp any host 172.16.0.10 eq 80
 permit tcp any host 172.16.0.10 eq 443
 deny ip any any
```

## Testing with Batfish

I loaded the configs for all four devices into Batfish as a snapshot and ran
reachability tests.

1. Is the LAN protected? I tested reachability from EDGE to 10.0.0.0/24. The
   traffic was blocked by the deny lines in BLOCK_INBOUND and dropped at the
   firewall interfaces (ethernet2 and ethernet1). Routing was correct, so
   the drop was the policy working, not a routing problem.
2. Can the public reach the DMZ web server? I tested from EDGE to
   172.16.0.10 on TCP port 80 and it was permitted by ALLOW_WEB, which is
   what I wanted.
3. Rule shadowing. I checked both ACLs and none of the important rules were
   shadowed by earlier lines.

I also made some config errors at first and fixed them. I documented the
errors in my lab notes, and the configs above are the corrected versions.

## What I learned

Writing ACL rules is the easy part. The harder part is proving the rules
behave the way you think they do, and that is what Batfish is for. Order
matters a lot too: specific permits first, deny all at the end, and the
anti-spoofing denies on the outside interface before any permit. Segmenting
the network only counts if you verify it, in this case LAN unreachable from
outside and DMZ reachable on 80/443 only.

## Evidence

Screenshots from my lab document, in the order I took them: the firewall
config with both ACLs, the edge/LAN/DMZ configs, the Batfish test setup, and
my answers to the lab questions.

![Lab screenshot 1](evidence/lab-screenshot-1.png)

![Lab screenshot 2](evidence/lab-screenshot-2.png)

![Lab screenshot 3](evidence/lab-screenshot-3.png)

![Lab screenshot 4](evidence/lab-screenshot-4.png)

![Lab screenshot 5](evidence/lab-screenshot-5.png)

![Lab screenshot 6](evidence/lab-screenshot-6.png)

![Lab screenshot 7](evidence/lab-screenshot-7.png)

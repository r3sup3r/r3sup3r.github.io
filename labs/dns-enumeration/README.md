# DNS Enumeration Lab — *The Map Before the Territory*

A self-contained DNS reconnaissance lab. One deliberately misconfigured BIND9
server for a fake company, `corp.lab`, and an attacker box with the tools to map
it. You pull the whole zone with a single unauthenticated transfer, read the
network's architecture out of its own hostnames, then shut the door and prove
it's shut.

Runs entirely on your machine. No internet target, nothing to point at anyone
else. **Everything here is vulnerable by design — don't copy this config
anywhere real.**

```
┌─────────────┐        corp.lab (172.30.0.0/24)        ┌─────────────┐
│  attacker   │  dig / host / dnsrecon / dnsenum  ───► │   dns (ns1) │
│ 172.30.0.20 │ ◄───  zone transfer, PTR sweep,   ──── │ 172.30.0.10 │
└─────────────┘        TXT leaks, wildcard noise        └─────────────┘
                                                   also on 127.0.0.1:5354
```

## Run it

```bash
docker compose up -d --build          # build + start both containers
docker compose exec attacker bash     # drop into the attacker box
# ... work the lab (see WALKTHROUGH.md) ...
docker compose down                   # tear it all down, no trace
```

From inside the attacker box the lab resolver is already set, so bare names work:

```bash
dig +short www.corp.lab
dig AXFR corp.lab @172.30.0.10        # the whole zone, unauthenticated
```

Prefer your own tools? The server is also published on the host:

```bash
dig AXFR corp.lab @127.0.0.1 -p 5354  # Linux/macOS/WSL with dig installed
nslookup                              # Windows: `server 127.0.0.1`, then `ls -d corp.lab`
```

## What's inside

| Path | What it is |
|------|------------|
| `docker-compose.yml` | the two-container network |
| `bind/named.conf` | **vulnerable** server config (open AXFR, open resolver) |
| `bind/zones/db.corp.lab` | forward zone: leaky hostnames, a secret in a TXT record, a wildcard |
| `bind/zones/db.172.30.0` | reverse zone (PTR records) |
| `attacker/` | the toolbox image + a small subdomain wordlist |
| `fix/named.conf.hardened` | the **hardened** config — apply it in the Verify step |
| `WALKTHROUGH.md` | the full loop with real output: Setup → Attack → Why → Fix → Verify → Detect |

## The holes, and what each one teaches

- **Zone transfer open to the world** (`allow-transfer { any; }`) — one `AXFR`
  dumps every record. Transfers are for your secondaries, nobody else.
- **Hostnames that name the network** — `ad01`, `jenkins-dev`, `vault`,
  `backup`, `fileserver`. Each one is free intel about technology and targets.
- **A secret in a TXT record** — credentials left in a note someone forgot is
  world-readable.
- **A wildcard record** — makes naive subdomain brute-forcing report thousands
  of false hits, which is exactly why the transfer is the real way in.
- **Recursion left on** — the authoritative server doubles as an open resolver.

The fix closes each one and the Verify step proves the same attack now fails,
while your legitimate secondary — holding a TSIG key — can still pull the zone.

## Requirements

Docker with Compose v2 (`docker compose`, not `docker-compose`). First build
pulls the BIND9 image and a Debian base; after that it runs offline.

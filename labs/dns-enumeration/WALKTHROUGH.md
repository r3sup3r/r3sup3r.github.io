# DNS Enumeration — Walkthrough

> Build → Understand → Break → Defend. We make `corp.lab` leak, pull it apart,
> explain *why* each query answers, shut every hole, then prove the same attack
> now fails and show what the defender saw the whole time.
>
> All output below is captured from the running lab, not reconstructed.

Bring it up and get a shell on the attacker box:

```bash
docker compose up -d --build
docker compose exec attacker bash
```

Inside the box, the resolver already points at the lab's DNS server
(`172.30.0.10`), so bare names resolve.

---

## §1 What we're looking at

DNS is the first map of a target. Before touching a single service you can
often learn the name servers, the mail path, the public services, the internal
hostnames, the IP ranges in use — sometimes a password someone pasted into a
record and forgot. None of it needs a login. Most of it needs one request.

`corp.lab` is a small company's authoritative server. We'll treat it the way you
would on an engagement: cheap questions first, then the one that empties the safe.

---

## §2 Attack

### 2.1 The records anyone can ask for

```bash
dig +short www.corp.lab          # 172.30.0.80
dig +short mail.corp.lab         # 172.30.0.25
dig corp.lab MX +short           # 10 mail.corp.lab.
dig corp.lab NS +short           # ns1.corp.lab.  ns2.corp.lab.
dig corp.lab TXT +short
```

That last one already pays off:

```
"v=spf1 mx -all"
"corp-lab: migration to ad01 in progress - legacy creds admin/Summer2026! still active on jenkins-dev"
```

A credential and two internal hostnames, straight out of a public TXT record.

### 2.2 The zone transfer — the whole map in one request

A secondary name server keeps itself in sync by asking the primary for the
entire zone: a transfer, `AXFR`. If the primary hands that to *anyone*, one
request dumps everything.

```bash
dig AXFR corp.lab @172.30.0.10
```

```
corp.lab.        3600 IN SOA  ns1.corp.lab. admin.corp.lab. 2026102201 ...
corp.lab.        3600 IN TXT  "corp-lab: migration to ad01 in progress - legacy creds admin/Summer2026! still active on jenkins-dev"
ad01.corp.lab.           IN A    172.30.0.5      ; domain controller
jenkins-dev.corp.lab.    IN A    172.30.0.60     ; CI, probably weak creds
gitlab-internal.corp.lab. IN A   172.30.0.61
backup.corp.lab.         IN A    172.30.0.70
fileserver.corp.lab.     IN A    172.30.0.72
staging.corp.lab.        IN A    172.30.0.81
test.corp.lab.           IN A    172.30.0.82
grafana.corp.lab.        IN A    172.30.0.90
vault.corp.lab.          IN A    172.30.0.99     ; secrets manager
vpn.corp.lab.            IN A    203.0.113.10
... 25 records total
```

The whole internal estate: a domain controller, CI, a secrets manager, backups,
staging. `dnsrecon` reads the same thing and flags the win for you:

```bash
dnsrecon -n 172.30.0.10 -d corp.lab -t axfr
```
```
[+] Zone Transfer was successful!!
[*]   TXT corp-lab: migration to ad01 in progress - legacy creds admin/Summer2026! ...
```

### 2.3 When the transfer is closed: brute force, and the wildcard trap

On a real target AXFR is usually denied, and you fall back to guessing names
from a wordlist. Try it here and watch the catch:

```bash
for s in www realname-ns1 definitely-not-real-xyz backup; do
  printf '%-32s -> ' "$s.corp.lab"; dig +short "$s.corp.lab"
done
```
```
www.corp.lab                     -> 172.30.0.80     # real
realname-ns1.corp.lab            -> 172.30.0.200    # does not exist
definitely-not-real-xyz.corp.lab -> 172.30.0.200    # does not exist
backup.corp.lab                  -> 172.30.0.80 ... -> 172.30.0.70   # real
```

Every guess "resolves." A **wildcard record** (`*.corp.lab`) answers for any
name nobody defined, so a brute-force list reports thousands of hits and hides
the handful of real ones. Recognising the wildcard (random names all return the
same IP, `172.30.0.200`) is the skill — and it's why the zone transfer, when you
can get it, beats brute force every time.

### 2.4 Reverse sweep — the network names itself back

```bash
dig +short -x 172.30.0.5     # ad01.corp.lab.
dig +short -x 172.30.0.99    # vault.corp.lab.
```

PTR records map IPs back to names. Sweep the range and the hosts introduce
themselves, transfer or no transfer.

---

## §3 Why it works

- **AXFR answers because it was told to.** `allow-transfer { any; }` in
  `named.conf` makes the primary hand the full zone to any client that asks.
  The protocol is working exactly as configured — the configuration is the bug.
- **Hostnames are intent.** `vault`, `ad01`, `jenkins-dev` exist because someone
  needed to reach those boxes by name. That same convenience hands an attacker a
  labelled map.
- **TXT records are world-readable notes.** DNS has no "internal only" by
  default. A credential in a TXT record is a credential published to the world.
- **The wildcard is a catch-all A record.** It exists so typos still land
  somewhere; the side effect is that negative answers disappear, which breaks
  brute-force enumeration's only signal.

---

## §4 Fix

Apply the hardened config to the running server:

```bash
docker compose cp fix/named.conf.hardened dns:/etc/bind/named.conf
docker compose restart dns
```

What changes, and why:

- **`allow-transfer { none; }` globally, then per zone `allow-transfer
  { key xfer-key; }`.** Transfers are allowed only to a client that proves it
  holds a shared **TSIG** key — your real secondary. IP allow-lists alone are
  weaker: AXFR runs over TCP, so a blind spoofer can't finish the handshake, but
  the list trusts whatever machine holds that address, whether someone took it
  over on the segment (ARP spoofing) or compromised the box behind it. TSIG
  makes the peer prove it holds the key.
- **`recursion no;`** — the authoritative server stops doubling as an open
  resolver.
- **No secrets in DNS** — the credential TXT record comes out entirely.
- **Split-horizon + drop the wildcard** (noted in the config): internal names
  live in an internal view the outside world never sees. The wildcard slows a
  brute-forcer down, but it turns every typo and guessed name into a valid
  answer and erases the failed-lookup spike you'd alert on (§6).

---

## §5 Verify

Re-run the exact attack from §2.2. It now fails:

```bash
dig AXFR corp.lab @172.30.0.10
```
```
; <<>> DiG <<>> AXFR corp.lab @172.30.0.10
;; ->>HEADER<<- opcode: QUERY, status: REFUSED, id: 62320
; Transfer failed.
```

Normal resolution is untouched — the server still does its job:

```bash
dig +short www.corp.lab          # 172.30.0.80
```

And the legitimate secondary, holding the key, still syncs — all 25 records:

```bash
dig AXFR corp.lab @172.30.0.10 \
  -y 'hmac-sha256:xfer-key:HkRcBMQsv2jDqx6vu8bR5fGZOQorc4r1ObwBUHuu/r8='
```

That's the test that matters: the attack fails, the business function keeps
working. A fix that breaks replication would just get reverted next week.

---

## §6 Detect

The server logged all of it. Read its query log:

```bash
docker compose exec dns cat /var/cache/bind/queries.log
```

**While it was vulnerable**, the transfer stands out — a full AXFR to a client
that is not your secondary:

```
queries:  client 172.30.0.20#40943 (corp.lab): query: corp.lab IN AXFR
xfer-out: client 172.30.0.20#40943 (corp.lab): transfer of 'corp.lab/IN': AXFR started (serial 2026102201)
xfer-out: client 172.30.0.20#40943 (corp.lab): transfer of 'corp.lab/IN': AXFR ended: 25 records
```

**After hardening**, the blocked attempt is logged as a security event — you see
the attacker try and fail, while the keyed transfer is tagged with its TSIG name:

```
security: client 172.30.0.20#43045 (corp.lab): zone transfer 'corp.lab/AXFR/IN' denied
xfer-out: client 172.30.0.20#44019/key xfer-key (corp.lab): transfer of 'corp.lab/IN': AXFR started: TSIG xfer-key
```

Both lines come from `172.30.0.20` because in this lab the attacker box also
plays the secondary, holding the key. On a real network the keyed transfer comes
from ns2's address (`172.30.0.11` in this zone), and that pairing, the known
address plus a valid key, is what "known secondary" means below.

Detection rules worth writing from this:
- **any AXFR from an address that isn't a known secondary** → alert; it's either
  a misconfiguration or reconnaissance, never normal client traffic
- **a spike of `NXDOMAIN`/failed lookups under one domain** → subdomain
  brute-forcing (you won't see this one here precisely because the wildcard
  suppresses the NXDOMAINs — which is itself worth flagging)

---

## 🎓 Lesson

A zone transfer isn't an exploit; it's a feature answering a question it should
have refused. Enumeration is mostly that — infrastructure truthfully answering
questions it was never meant to take from you. The pentester's edge isn't a
tool, it's knowing which cheap question empties the safe, and the defender's
edge is logging the question and knowing a secondary from a stranger.

Tear down when you're done:

```bash
docker compose down
```

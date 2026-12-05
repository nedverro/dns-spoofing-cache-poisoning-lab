# DNS Spoofing & Cache Poisoning — Isolated Lab

A hands-on offensive-security lab demonstrating how the classic (unauthenticated)
DNS protocol can be abused to silently redirect a victim to an attacker-controlled
machine — and how it is detected and defended against.

> **Academic project** — UIR / ESIN, ING4 (Génie Informatique & Cybersécurité).
> My role on the team: **offensive track** (the attacks).
>
> ⚠️ **Ethics & scope.** Everything runs on a fully **isolated host-only network**
> (`10.10.10.0/24`), against my own virtual machines and the reserved test domain
> `lab.test` (RFC 6761). No real target, no data collection, nothing leaves the lab.

---

## What this project shows

| Technique | Status | Idea in one line |
|-----------|--------|------------------|
| **DNS Spoofing (MITM)** | ✅ Done | Sit between victim and resolver (ARP poisoning) and forge DNS replies |
| **DNS Cache Poisoning** | ✅ Done | The forged answer is cached and keeps being served after the attack stops |

---

## Lab architecture

Three VMs on an isolated host-only segment. The resolver keeps a second NAT
interface for recursion to the Internet; the attacker and victim have **no** route
outside the lab.

```
                 ┌──────────────┐
                 │   Internet   │  (resolver only, via NAT)
                 └──────┬───────┘
                 ┌──────┴────────────┐
                 │ Resolver · BIND9  │  10.10.10.10
                 │ Ubuntu Server     │
                 └──────┬────────────┘
   Isolated host-only network — 10.10.10.0/24
        ┌───────────────┴───────────────┐
 ┌──────┴───────┐                 ┌──────┴────────┐
 │  Attacker    │ 10.10.10.20     │ Victim/Client │ 10.10.10.30
 │  Kali Linux  │                 │ Windows 10    │
 └──────────────┘                 └───────────────┘
```

| Machine  | IP            | OS                    | Role |
|----------|---------------|-----------------------|------|
| Resolver | 10.10.10.10   | Ubuntu Server + BIND9 | Legitimate DNS resolver (target of poisoning) |
| Attacker | 10.10.10.20   | Kali Linux            | MITM, forged DNS replies, trap web page |
| Victim   | 10.10.10.30   | Windows 10            | Generates DNS requests, gets redirected |

**Build note (troubleshooting).** The lab was originally designed for VMware. I
rebuilt it on **VirtualBox over CachyOS Linux**, which meant recreating the whole
network layer: a host-only network on `vboxnet0`, whitelisting `10.10.10.0/24` in
`/etc/vbox/networks.conf`, disabling VirtualBox's host-only DHCP, and fixing the
resolver's Netplan (it referenced VMware interface names `ens33`/`ens34` that don't
exist under VirtualBox — remapped to `enp0s17`/`enp0s8`). On Kali, the lab interface
is `eth1` (host-only) and `eth0` is NAT.

---

## Attack — DNS Spoofing via Man-in-the-Middle

### Principle

Two steps:

1. **ARP spoofing** — the attacker poisons the ARP tables (IP → MAC) of the victim
   and the resolver, so all of the victim's traffic physically flows through Kali.
   IP forwarding is enabled so normal traffic is relayed transparently (the attack
   stays stealthy).
2. **DNS spoofing** — Ettercap's `dns_spoof` plugin intercepts the query for
   `www.lab.test` and answers *faster* than the real resolver, with the attacker's
   IP. Classic DNS does not authenticate its replies, so the victim accepts the
   first one it receives.

```bash
# On the attacker (Kali) — one command does both ARP MITM and DNS forging
sudo ettercap -T -q -i eth1 -P dns_spoof -M arp /10.10.10.30// /10.10.10.10//
```

### Walkthrough & evidence

**1. The attacker hosts a trap page** and declares the spoofing rule
(`www.lab.test → 10.10.10.20`).

![Attacker page served](screenshots/01-attacker-page-served.png)
![Ettercap DNS rule](screenshots/02-ettercap-dns-rules.png)

**2. The MITM + DNS spoofing is launched.** Both targets are ARP-poisoned and the
`dns_spoof` plugin is active.

![Ettercap MITM started](screenshots/03-ettercap-mitm-started.png)

**3. The victim resolves `www.lab.test`** — and gets the attacker's IP
(`10.10.10.20`) instead of the real `10.10.10.10`.

![Victim nslookup spoofed](screenshots/04-victim-nslookup-spoofed.png)

**4. The victim opens the site in a browser.** The address bar still reads
`www.lab.test`, but the page is served by the attacker — the user notices nothing.

![Victim browser trapped](screenshots/05-victim-browser-trapped.png)

**5. The forged packet, captured in Wireshark.** The DNS answer maps
`www.lab.test → 10.10.10.20`.

![Forged DNS packet](screenshots/06-forged-dns-packet.png)

> **Key detail.** In the forged response the **IP source** is the resolver
> (`10.10.10.10`), but the **Ethernet source MAC** is Kali's. The packet *claims* to
> come from the resolver while physically originating from the attacker — the
> material fingerprint of the spoofing. Ettercap also logs each forgery:
>
> ![Ettercap spoof confirmation](screenshots/08-ettercap-spoof-confirmation.png)

**6. The attack is reversible and contained.** After stopping Ettercap (which
restores the ARP tables) and flushing the victim's DNS cache, `www.lab.test` resolves
to `10.10.10.10` again.

![nslookup restored](screenshots/07-nslookup-restored.png)

### Baseline vs attack

| Element | Normal | Spoofed |
|---------|--------|---------|
| `www.lab.test` resolves to | 10.10.10.10 | **10.10.10.20** |
| Real source of the reply | Authoritative resolver | Attacker (MITM) |
| Transaction ID | matches the query | matches (reused by the attacker) |
| Reply authentication | none (plain DNS) | none → the forgery is accepted |
| Result for the user | real site | attacker's site |

---

## Defenses

What closes the door this attack walks through:

- **DNSSEC** — cryptographically signs DNS records, so a forged answer fails
  validation.
- **Encrypted DNS (DoH / DoT)** — the query/response can't be read or injected on
  the wire.
- **ARP inspection / MITM detection** — spot the ARP poisoning that enables the
  interception in the first place.
- **HTTPS + certificate validation** — even on the wrong IP, a valid certificate for
  the real domain can't be presented.

---

## Attack — DNS Cache Poisoning

### Principle

DNS spoofing (above) rewrites a single live answer: stop the attack and it stops.
Cache poisoning goes further — the forged answer is **stored in the victim's DNS
cache** and keeps being served after the attacker is gone, until its TTL expires or
the cache is flushed. The setup is identical to the spoofing attack (ARP MITM +
Ettercap `dns_spoof`); the difference is that an application-level lookup (`ping`)
writes the answer into the Windows DNS cache, where it persists.

### The proof

During the attack, the victim caches `www.lab.test → 10.10.10.20` (TTL 3600 s):

![Poisoned cache entry](screenshots/09-poisoned-cache-entry.png)

I then **stop the attack** — Ettercap restores the ARP tables, so the attacker is no
longer on the wire — and, *without flushing the cache*, compare two commands:

![Persistence proof](screenshots/10-persistence-proof.png)

- `ping www.lab.test` → **10.10.10.20** — reads the poisoned cache, with the attack
  already stopped
- `nslookup www.lab.test 10.10.10.10` → **10.10.10.10** — queries the resolver
  directly, bypassing the cache

Same name, two different answers: the poison lives in the cache and **survives the end
of the attack**. That persistence is exactly what separates cache poisoning from the
live spoofing above. A `flushdns` then restores correct resolution, confirming the
experiment is reversible and contained:

![Cache restored](screenshots/11-cache-restored.png)

### Scope & limits (honest)

This poisons the **client** cache (the Windows stub resolver). Poisoning the
**recursive resolver's** cache (BIND) is out of reach in this topology: the resolver
reaches the Internet over its NAT interface, outside the attacker's host-only segment,
and modern BIND randomizes the source port and Transaction ID and enforces bailiwick
checks (anti-Kaminsky). The resolver's cache is in fact DNSSEC-validated — dumping it
shows the entry marked `; secure` with RRSIG signatures:

![BIND cache secure](screenshots/12-bind-cache-secure.png)

So resolver-cache poisoning is presented as analysis, and client-cache poisoning as
the practical demonstration.

---

## Tools

VirtualBox · Ubuntu Server + BIND9 · Kali Linux · Windows 10 · Ettercap · Wireshark ·
`dig` / `nslookup`

## Author

**Nouar Riyad** — ING4 Cybersecurity, UIR / ESIN · GitHub [@nedverro](https://github.com/nedverro)

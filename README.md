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
| **DNS Cache Poisoning** | 🚧 In progress | Poison the resolver's cache so *every* client gets the fake answer |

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

## Cache Poisoning (next)

Where DNS spoofing targets a single victim on the LAN, **cache poisoning** targets the
**resolver's cache** itself: poison it once and every client that queries it is
redirected. Write-up and evidence coming.

---

## Tools

VirtualBox · Ubuntu Server + BIND9 · Kali Linux · Windows 10 · Ettercap · Wireshark ·
`dig` / `nslookup`

## Author

**Nouar Riyad** — ING4 Cybersecurity, UIR / ESIN · GitHub [@nedverro](https://github.com/nedverro)

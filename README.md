<p align="center">
  <a href="https://no-do.dev"><img src="assets/banner.svg" width="100%" alt="eva420 · NO-DO · security and OSINT engineering · Remote · EU"></a>
</p>

```
NO-DO(7)             offensive security · OSINT/GEOINT              NO-DO(7)
```

eva420 - engineering home of NO-DO: reverse-engineering, OSINT/GEOINT and authorized offensive tooling

<p align="center">
  <a href="https://no-do.dev"><img alt="Live site: no-do.dev" src="https://img.shields.io/badge/live-no--do.dev-1F2630?style=flat-square&labelColor=0A0E14"></a>
  <a href="https://github.com/eva420/salat-stealer-analysis"><img alt="Public research at TLP:CLEAR" src="https://img.shields.io/badge/research-TLP%3ACLEAR-1F2630?style=flat-square&labelColor=0A0E14"></a>
  <a href="./SECURITY.md"><img alt="Security policy and signed downloads" src="https://img.shields.io/badge/policy-SECURITY.md-1F2630?style=flat-square&labelColor=0A0E14"></a>
</p>

<div align="center">
<sub>Founder &amp; principal engineer · <a href="https://no-do.dev">NO-DO</a> · <em>Desmonto amenazas reales y construyo lo que las responde.</em></sub>
</div>

## `whoami`

I reverse-engineer live threats, then build the OSINT/GEOINT and authorized-offensive tooling that answers them. NO-DO is a founder-led security and OSINT studio: one person covers recon, authorized operation, infrastructure, signed evidence and deploy on Cloudflare. Offensive and defensive work, always with written authorization.

## `~/.plan`

```
$ cat ~/.plan                                        last updated 2026-12-15
  grimz       downloads ship a minisign (Ed25519) signature; key in keys/
  tracez      entity graph over 53 open sources, 18 more on the live map
  attest      public verifier online at verify.no-do.dev
  salat       IOC status as observed Aug-Sep 2026, not re-verified since
```

## `SEC/01 · Public research`

[`salat-stealer-analysis`](https://github.com/eva420/salat-stealer-analysis) is an independent, end-to-end reverse-engineering of an active Go-based Malware-as-a-Service infostealer (Salat Stealer / WebRat, sold by Russian-speaking actors).

```
trojanized "gamer tools" pack
  └─ garble-obfuscated Go loader ........... Ghidra, headless
       ├─ embedded payload ................. ChaCha20-Poly1305 + zstd, CBOR chunks
       │    └─ 12.5 MB PE32 stealer ........ detonated in an isolated lab
       │         └─ C2 off the TLS ClientHello SNI, behind DoH
       └─ remote update .................... GitHub Releases
passive urlscan.io pivot by IP: 5 documented C2 domains -> 12 + a live admin panel
```

The admin panel's origin was exposed by an operator OPSEC failure. Attribution stays group-level and sanitized: no victim data, no named individuals. The write-up ships a full IOC table and a machine-readable [`iocs.csv`](https://github.com/eva420/salat-stealer-analysis/blob/main/iocs.csv).

## `SEC/02 · Capabilities`

What I work on and where you can check it. Product code is private; each row points to a public repo or a live site.

| Discipline | Where to check it |
|---|---|
| Malware RE & threat intelligence | [salat-stealer-analysis](https://github.com/eva420/salat-stealer-analysis): Ghidra RE, payload decryption, live C2 discovery, published IOCs *(public)* |
| OSINT / GEOINT | [TRACEZ](https://tracez.no-do.dev): entity graphs, aircraft and ship watch, satellite imagery, GNSS integrity, timestamped evidence *(in production)* |
| Authorized offensive security | [GRIMZ](https://grimz.no-do.dev): scope-bound pentest tooling, live billing *(in production)* |
| Edge infrastructure & applied crypto | Cloudflare Workers + D1; Ed25519 node-locked licensing and signed evidence. Applied crypto shown publicly in the [salat payload decryption](https://github.com/eva420/salat-stealer-analysis) (ChaCha20-Poly1305) |

## `SEC/03 · In production`

Research turned into tooling. Each product has its own site, so it can be checked without access to a private repo.

```
  TRACEZ                 GRIMZ                    ATTEST
  investigate    --->    operate in scope  --->   sign + timestamp
  graph, map, watch      deny-by-default          Ed25519 + RFC 3161
                                                      │
                                                      └── third party verifies, no account
```

| Product | What it is | Status |
|---|---|---|
| [TRACEZ](https://tracez.no-do.dev) | OSINT/GEOINT workspace for investigations that cross records, territory and platforms: an entity graph with timeline and human-confirmed AI expansion over 53 open sources; a live map with 18 more (civil and military flights, AIS ships from a dedicated EU collector, wildfires, GNSS integrity, Sentinel-2/Landsat imagery); aircraft and ship watches with zone, loitering and AIS-gap alerts; plain-language questions to the map answered with cited, dated sources; web capture and Ed25519-signed reports with an RFC 3161 timestamp anyone can verify without an account; and an MCP server for AI agents. Cloudflare Workers + D1 + R2. Mobile Lighthouse 99 · CLS 0. | live, public beta |
| [GRIMZ](https://grimz.no-do.dev) | Authorized-pentest product: deny-by-default scope enforcement, node-locked licensing, enterprise engagements and controlled-intrusion training labs. | live, billing |
| [ATTEST](https://verify.no-do.dev) | Signs a finished case as a dossier a third party can verify without an account: Ed25519 signature plus an RFC 3161 timestamp, with a public verifier. | live |

## `SEC/04 · Rules of engagement`

How the work is kept inside its limits:

- Offensive capability is gated on written scope and rules of engagement, enforced in code. GRIMZ ships deny-by-default scope: out-of-scope targets are refused by construction.
- Licensing is node-locked (Ed25519): tooling runs where it is authorized to run, and nowhere else.
- Deliverables are Ed25519-signed, so a third party can check integrity and origin without trusting me.
- Public research ships at TLP:CLEAR with IOCs for blue teams; attribution stays group-level; labs are isolated and disposable.
- NO-DO does not sell hosted offensive capability. That liability line is held on purpose.

Coordinated disclosure, full policy and how to verify a signed GRIMZ download: [`SECURITY.md`](./SECURITY.md) · [contacto@no-do.dev](mailto:contacto@no-do.dev)

## `SEC/05 · Stack`

TypeScript (strict) end to end · Python for tooling and analysis · Go for reverse-engineering and binary internals · Cloudflare Workers + D1 at the edge · Ed25519 for node-locked licensing and signed evidence · Ghidra and `tshark` for reverse-engineering · a local LLM for analysis, so investigation data never leaves the box.

## `SEC/06 · Engage`

Authorized security and OSINT engagements, research collaboration or hiring:

```
mail   contacto@no-do.dev
web    https://no-do.dev
```

<sub>Open to collaboration and select security roles. · Abierto a colaboración y a proyectos seleccionados.</sub>

---

<sub>NO-DO · Murcia · 2026 · the GRIMZ signing key never lives on the download server</sub>

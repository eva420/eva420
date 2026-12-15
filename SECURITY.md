# Security Policy

NO-DO builds security and OSINT tooling (TRACEZ and GRIMZ) and publishes
independent threat research. If you find a vulnerability in a NO-DO product or an
error in published research, please report it privately first.

## Reporting a vulnerability

- Email: contacto@no-do.dev
- Please include the affected asset or URL, the impact, and clear reproduction steps.
- Expect acknowledgement within 72 hours. We will agree a coordinated-disclosure
  timeline with you before anything is published.

## Scope

- **In scope:** NO-DO web properties under `*.no-do.dev` and research in this
  account's public repositories.
- **Out of scope:** third-party infrastructure, volumetric denial-of-service,
  social engineering, and physical attacks.

## Public research

Threat research in this account ships at **TLP:CLEAR** for defenders. Corrections
and additional sightings are welcome as issues on the relevant repository.

## Signed GRIMZ downloads

Every GRIMZ download (`https://download.no-do.dev/grimz-linux-x64.tar.gz`) ships
with a detached [minisign](https://jedisct1.github.io/minisign/) signature
(`.minisig`, Ed25519). The signing key never lives on the download server. The
public key is published in two places the download server does not control, and
they must match:

- [`keys/grimz-release.pub`](keys/grimz-release.pub) in this repository
- <https://no-do.dev/keys/grimz-release.pub>

```
untrusted comment: minisign public key A2AC77E3B024A534
RWQ0pSSw43esolKy/pM6sVGh+PbMMwQnRs/Mbqy0JNUr8E4dYnxlVnb/
```

Verify a download:

```sh
curl -fLO https://download.no-do.dev/grimz-linux-x64.tar.gz
curl -fLO https://download.no-do.dev/grimz-linux-x64.tar.gz.minisig
minisign -Vm grimz-linux-x64.tar.gz -P RWQ0pSSw43esolKy/pM6sVGh+PbMMwQnRs/Mbqy0JNUr8E4dYnxlVnb/
```

`Signature and comment signature verified` means the file is the one NO-DO signed.
Anything else: do not run it, and write to contacto@no-do.dev.

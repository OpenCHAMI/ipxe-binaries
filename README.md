# iPXE Binaries

Builds of [iPXE](https://ipxe.org/) pinned to a specific upstream release, with an [embedded script](./config/init.ipxe) that supports DHCPv4 and DHCPv6 boot configuration.

[![hydrun CI](https://github.com/OpenCHAMI/ipxe-binaries/actions/workflows/hydrun.yaml/badge.svg)](https://github.com/OpenCHAMI/ipxe-binaries/actions/workflows/hydrun.yaml)

## Overview

This repository builds iPXE binaries from a **pinned upstream version** (currently **v2.0.0**) with an embedded boot script.

The embedded script accounts for both DHCPv4 and DHCPv6. For DHCPv4, it obtains a DHCPv4 lease, then chainloads `/config.ipxe` from the TFTP server identified by DHCP option 17 (`root-path`). For DHCPv6, it explicitly configures IPv6 and chainloads the bootfile URL received in DHCPv6 option 59 (`filename`). DHCPv6 booting is supported by the UEFI binaries; legacy BIOS builds do not include IPv6 support.

### Why v2.0.0?

iPXE v2.0.0 (released 2026-03-06) includes critical improvements over the previously used v0.0.5 build:

- **Broadcom NetXtreme-E (BCM57508) error-recovery fix** — resolves PXE boot failures with BCM57508 NICs running firmware 23.21.13.34 and later.
- UEFI Secure Boot support.
- New CPU architecture support (LoongArch64, RISC-V).
- TLS improvements (DHE, ECDHE, GCM, X25519, P-256/P-384, ECDSA).
- Additional NIC drivers (Intel 100GbE, Marvell AQtion, Google GVE, and more).

### Build Targets

Binaries are built with HTTPS support enabled for the following [iPXE build targets](https://ipxe.org/appnote/buildtargets):

| Binary | Target | Use Case |
|--------|--------|----------|
| `ipxe-i386.kpxe` | `bin-i386-pcbios/ipxe.kpxe` | Legacy BIOS (i386) |
| `ipxe-i386.efi` | `bin-i386-efi/ipxe.efi` | 32-bit UEFI |
| `ipxe-x86_64.efi` | `bin-x86_64-efi/ipxe.efi` | 64-bit UEFI (all drivers) |
| `snponly-x86_64.efi` | `bin-x86_64-efi/snponly.efi` | 64-bit UEFI via SNP (Broadcom BCM57508 etc.) |
| `undionly.kpxe` | `bin-x86_64-pcbios/undionly.kpxe` | Legacy BIOS via UNDI |
| `ipxe-arm32.efi` | `bin-arm32-efi/snp.efi` | ARM 32-bit UEFI |
| `ipxe-arm64.efi` | `bin-arm64-efi/snp.efi` | ARM 64-bit UEFI |
| `snponly-arm64.efi` | `bin-arm64-efi/snponly.efi` | ARM 64-bit UEFI via SNP |

Also included is a [bofied](https://github.com/pojntfx/bofied) configuration file ([config.go](./config/config.go)) and an example iPXE script ([config.ipxe](./config/config.ipxe)).

## Installation

A release `.tar.gz` archive is uploaded to [GitHub releases](https://github.com/OpenCHAMI/ipxe-binaries/releases). The [coresmd](https://github.com/OpenCHAMI/coresmd) container automatically fetches the latest release at build time.

## Building Locally

```shell
$ git clone https://github.com/OpenCHAMI/ipxe-binaries.git
$ cd ipxe-binaries
$ hydrun -o debian:bookworm -i ./Hydrunfile c
```

To build with a different iPXE version:

```shell
$ IPXE_VERSION=v2.0.0 hydrun -o debian:bookworm -e "-e IPXE_VERSION=${IPXE_VERSION}" -i ./Hydrunfile c
```

### Embedding a private CA (internal HTTPS boot)

The standard binaries trust only the iPXE root CA, which validates public
endpoints through cross-signed certificates downloaded from `ca.ipxe.org`.
Deployments that serve boot artifacts over HTTPS with a private CA can instead
embed their own CA certificate(s) at build time with the optional
`IPXE_TRUST_CA` environment variable: a comma-separated list of PEM files, each
containing exactly one CA certificate. Relative paths are resolved against the
repository root, which hydrun mounts at `/data` inside the build container.

```shell
# Single private CA
$ cp /path/to/my-root-ca.crt .
$ hydrun -o debian:bookworm -e "-e IPXE_TRUST_CA=my-root-ca.crt" ./Hydrunfile c

# Multiple CAs
$ hydrun -o debian:bookworm -e "-e IPXE_TRUST_CA=site-a-ca.crt,site-b-ca.crt" ./Hydrunfile c
```

When `IPXE_TRUST_CA` is set, the build:

- passes the files to make as both `CERT=` and `TRUST=`;
- sets `CROSSCERT` to an empty string in `config/crypto.h`, which sets the
  compiled-in `ca.ipxe.org` cross-certificate fallback to empty;
- fails if an input file is missing, is not a single PEM certificate, is not a
  CA certificate (`basicConstraints` `CA:TRUE`), or if the built EFI binaries
  do not contain the requested trust anchors.

Server leaf certificates are rejected by `IPXE_TRUST_CA`: iPXE treats any
configured fingerprint as a root without checking the CA constraint, so only CA
certificates are accepted there. To trust one specific server certificate, pin
it with `IPXE_TRUST_PIN` instead (see below).

When `IPXE_TRUST_CA` and `IPXE_TRUST_PIN` are both unset (the default), none of
these steps run and the build is unchanged.

### Pinning a server certificate

Some boot servers have a certificate issued by a CA that must not be trusted
for anything else, for example an enterprise CA that also issues certificates
for other hosts, or a storage system whose HTTPS certificate comes from its
own PKI. Embedding that CA would let iPXE accept **any** server certificate
it issues, including one presented by a different host. `IPXE_TRUST_PIN`
trusts only the exact certificate given:

```shell
# Pin the storage server's certificate, and trust the boot server's private CA
$ cp /path/to/storage-server.crt /path/to/my-root-ca.crt .
$ hydrun -o debian:bookworm \
    -e "-e IPXE_TRUST_CA=my-root-ca.crt -e IPXE_TRUST_PIN=storage-server.crt" ./Hydrunfile c

# Pins only
$ hydrun -o debian:bookworm -e "-e IPXE_TRUST_PIN=server-a.crt,server-b.crt" ./Hydrunfile c
```

`IPXE_TRUST_PIN` is a comma-separated list of PEM files, each containing exactly
one certificate. It can be used alone or together with `IPXE_TRUST_CA`; both
lists are passed to make as `CERT=` and `TRUST=`, and everything listed for
`IPXE_TRUST_CA` above (empty `CROSSCERT`, post-build fingerprint checks)
applies to both. A pinned certificate:

- must not be a CA certificate (`basicConstraints` `CA:TRUE` belongs in
  `IPXE_TRUST_CA`);
- must allow TLS server authentication when it has an `extendedKeyUsage`
  extension;
- must not be expired at build time;
- must not be listed twice (in either variable).

How iPXE treats a pin (`src/crypto/x509.c`, `src/net/tls.c`):

- the certificate is accepted only when its SHA-256 fingerprint matches, so a
  different certificate from the same CA is **not** trusted;
- it cannot vouch for any other certificate: iPXE requires `CA:TRUE` on every
  issuer;
- its validity period and the server name (subjectAltName or commonName) are
  still checked.

A pin is tied to one certificate, so the binaries must be rebuilt whenever that
server certificate is renewed or replaced; until then, iPXE rejects the new
certificate.

#### Tradeoffs

Opting in changes what the resulting binaries will trust:

- **The built-in iPXE root CA is replaced, not extended.** iPXE uses its own
  root only when no `TRUST` list is given at build time (see
  `src/crypto/rootcert.c`). Binaries built with `IPXE_TRUST_CA` or
  `IPXE_TRUST_PIN` trust only the listed CAs and pinned certificates, so they
  can no longer validate endpoints that rely on the iPXE root and the
  cross-signed certificate flow, such as public HTTPS servers.
  There is no option to append to the iPXE root.
- **The compiled-in cross-certificate fallback is empty.** By default, every
  server chain must be completed from the certificates the server presents
  plus the embedded certificates. An administrator may still explicitly
  configure the iPXE `crosscert` setting (for example via DHCP) to use an
  internal certificate-chain mirror; that runtime setting takes
  precedence over the compiled-in default (see `src/net/validator.c`).
- **The trusted roots cannot be overridden at runtime.** Because `TRUST` is set
  at build time, iPXE disables runtime overrides through the `trust` setting
  (for example, from DHCP).

See [iPXE: Cryptography](https://ipxe.org/crypto) for details on `CERT` and
`TRUST`.

## Acknowledgements

- [ipxe/ipxe](https://github.com/ipxe/ipxe) provides the sources that the binaries are built from.

## License

iPXE Binaries (c) 2024 Felicitas Pojtinger and contributors

SPDX-License-Identifier: GPL-2.0

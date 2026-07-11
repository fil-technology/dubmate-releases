# DubMate — Official Releases

This is the **official binary and update repository** for **DubMate**, a macOS app.

> **No source code is published here.** This repository hosts only downloadable
> notarized release binaries, update metadata (Sparkle appcasts), release notes,
> and public checksums.

## Supported platform

- **macOS on Apple silicon** (arm64)
- Intel Macs are **not** supported.

## Minimum system requirements (provisional)

- **macOS 14.0 (provisional)** — the minimum supported macOS version is not yet
  finalized and may change before the first public release.
- Apple silicon Mac (M-series).

## Where to download DubMate

Official DubMate builds will be published as **GitHub Releases of this
repository**:

- https://github.com/fil-technology/dubmate-releases/releases

There are **no releases yet.** Do not trust DubMate binaries obtained from any
other location.

### Automatic updates

DubMate uses [Sparkle](https://sparkle-project.org) for in-app updates. The
update feed will be served from a placeholder domain:

- `https://updates.dubmate.app/appcast.xml` — **PLACEHOLDER, not yet live.**

> The `updates.dubmate.app` domain is a clearly-marked placeholder and is **not
> operational**. The `appcast.xml` / `appcast-beta.xml` files in this repository
> are placeholders and are **not** valid production update feeds yet.

## Verifying your download (SHA-256)

Every release will ship a matching checksum file under
[`checksums/`](./checksums/) named `X.Y.Z.sha256`.

To verify a download:

```sh
# Download the app archive and its checksum file, then:
shasum -a 256 -c 1.0.0.sha256
```

A successful check prints `OK`. If verification fails, **do not run the app** —
delete it and re-download from the official GitHub Releases page.

## Reporting security or support issues

- **Security:** email **fil@fil.technology** — see [`SECURITY.md`](./SECURITY.md).
- **Support / general questions:** email **fil@fil.technology**.

## What is NOT in this repository

To be explicit, this public repository **never** contains:

- Application **source code**
- **Certificates** or **private keys** (signing, notarization, or otherwise)
- **Payment**, **webhook**, or other **secrets**
- **Customer data** or private **crash reports**
- Restricted **model weights** or other proprietary assets

Builds distributed here are **Developer ID signed and notarized** by Apple.

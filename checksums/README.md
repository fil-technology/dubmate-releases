# Checksums

This directory holds **SHA-256 checksum files** for official DubMate releases.

Each release ships a file named after its version:

```
checksums/
  1.0.0.sha256
  1.0.1.sha256
  ...
```

Each `X.Y.Z.sha256` file contains one or more lines in the standard
`shasum` format:

```
<sha256-hex>  DubMate-X.Y.Z.zip
```

> There are no checksum files yet — DubMate has not had a public release.

## How to verify a download

1. Download the DubMate archive and its matching `X.Y.Z.sha256` file from the
   [GitHub Releases page](https://github.com/fil-technology/dubmate-releases/releases).
2. Put both files in the same folder.
3. Run:

   ```sh
   shasum -a 256 -c 1.0.0.sha256
   ```

A successful verification prints `OK`:

```
DubMate-1.0.0.zip: OK
```

If you see `FAILED`, **do not open the app.** Delete the download and fetch it
again from the official Releases page. If it still fails, report it to
**fil@fil.technology**.

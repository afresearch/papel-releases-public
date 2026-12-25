# Papel releases

Papel is downloaded from [papel.page/download](https://papel.page/download). This repository
holds, apart from that site, what you need to check that a download is the file we signed:
the release public key, and each release's checksums and signatures.

## The release public key

```
8abbf064b00dd9d4e7da68d7e7205740558d575f288e2f53b16e20e19d34f177
```

This is an Ed25519 public key, in hex. The same key is in
[`release-public-key.pem`](release-public-key.pem), the form OpenSSL reads. It is the key's
fingerprint wherever papel.page shows one. If the two ever differ, trust this repository and
write to the address on [papel.page/support](https://papel.page/support).

## Releases

| Version | File | SHA-256 |
|---|---|---|
| 1.0.0 | `Papel.dmg` (Mac) | `df1b0fb05fa6d05779a51e7945653f97d74e9c360500415a8afc9da968bfc875` |
| 1.0.0 | `Papel-x86_64.AppImage` (Linux) | `b75021e98590d397645dd6b10bd5c78632b45797373df071d914bc4b634e4337` |
| 1.0.1 | `Papel.dmg` (Mac) | `05be70c661c68f5c34ce19dd21d5299de11ca78dc231786abfbe98db697f9d3b` |
| 1.0.1 | `Papel-x86_64.AppImage` (Linux) | `553f9ab14d306e0dd8808a388521c12d929b2d7835f518023b17f9796b433dc8` |
| 1.0.2 | `Papel.dmg` (Mac) | `98d69b71913bd9cd10e787464ddee6a9390f75bd203a43dabcf77fde4b51b19e` |
| 1.0.2 | `Papel-x86_64.AppImage` (Linux) | `445e713f9cda538f89113abc5886032bde5d005bd78c1735a82d896edccbd4f1` |
| 1.0.2 | `Papel-Linux.tar.gz` (Linux) | `2c830edc4192fa5c926765ef527d6a514246331a93a9f6bbfb574e259a04a0af` |
| 1.0.3 | `Papel.dmg` (Mac) | `8fb5d9c138c062b0c6f136a67ab743ebb14beb4c868d0e2bb5eb586b6d6f9822` |
| 1.0.3 | `Papel-Linux.tar.gz` (Linux) | `311a87ecbd544219558a1931f9fbe4ec03fd746347a1bcbe50830458dff8162c` |
| 1.0.3 | `Papel-x86_64.AppImage` (Linux, inside the installer) | `69cf4c71ca720207dfca6f694e2391f187f10afd0576cb42671a5a2f8131213c` |
| 1.0.4 | `Papel.dmg` (Mac) | `6fa38e16b1e946eb3c514e46e0ce23b5e5effbdc5e7ca235b666317686db5c35` |
| 1.0.4 | `Papel-Linux.tar.gz` (Linux) | `65ffd71c8b6aa0f676108d7c03e2386b11e1ca38d1dd8ccab13c04d2b693d551` |
| 1.0.4 | `Papel-x86_64.AppImage` (Linux, inside the installer) | `d7cb40c75c56ccb2b828296b702b1c85c08d4745706c0ac8c890788c61f980a1` |

Each release's `.sha256` and `.sig` files are under [`releases/`](releases).

## Checking a download

You need OpenSSL 3.0 or newer. Run these in the folder that holds the download and this
repository's `release-public-key.pem` and the file's `.sig`. The example is the Linux download;
for the Mac, use `Papel.dmg` and, if `sha256sum` is not installed, `shasum -a 256` in its
place.

1. Compute the file's SHA-256 and compare it with the table above:

   ```
   sha256sum Papel-Linux.tar.gz
   ```

2. Rebuild the line that was signed. It is `papel-release-v1`, the file name, the version and
   the SHA-256, separated by single spaces, with no line ending:

   ```
   printf 'papel-release-v1 %s %s %s' Papel-Linux.tar.gz 1.0.4 \
       "$(sha256sum Papel-Linux.tar.gz | cut -d' ' -f1)" > line.txt
   ```

3. Verify the signature over that line:

   ```
   openssl pkeyutl -verify -pubin -inkey release-public-key.pem -rawin \
       -in line.txt -sigfile Papel-Linux.tar.gz.sig
   ```

   `Signature Verified Successfully` means the file is the one we signed. Anything else
   means it is not: do not open it.

On a Mac, macOS also checks the download itself: every Papel for Mac is signed with our
Developer ID and notarized by Apple.

## If the key changes

The key changes only if it is lost or exposed. A new key is added here and on papel.page in
the same release, and the old key stays in this file, marked as replaced, with the date.

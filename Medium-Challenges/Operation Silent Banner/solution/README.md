# Solution Overview — Operation Silent Banner

## Mechanism Summary

This challenge combines PNG file-format forensics with RSA private-key reconstruction. Standard PNG decoders validate the 8-byte file signature and `IHDR` chunk header before rendering pixel data, so repairing those corrupted bytes restores visibility of the Base64-encoded prime factors `p` and `q`. Using `p`, `q`, and the public exponent `e` from `signing_pub.pem`, an analyst computes $\phi(n) = (p - 1)(q - 1)$ and $d \equiv e^{-1} \pmod{\phi(n)}$ to reconstruct the private key and decrypt `exfil_manifest.txt`.

## High-Level Steps

1. **Inspect and repair the PNG header:** Examine `evidence/release_banner.png` in a hex editor or script to identify the corrupted magic bytes and `IHDR` chunk identifier, then restore them to standard PNG values.
or use the pyhton script given below

```
from pathlib import Path

data = bytearray(Path("path-to-corrupted-file").read_bytes())
data[0:4] = b"\x89PNG"
data[12:16] = b"IHDR"
Path("path-to-save-repaired-file").write_bytes(data)
```
2. **Extract `p` and `q`:** Open the repaired image to read the Base64-encoded values for `p` and `q`, and decode them back to integers.
3. **Reconstruct the RSA private key:** Parse `n` and `e` from `evidence/signing_pub.pem`, verify `p * q == n`, and compute the private exponent `d`.
4. **Decrypt the manifest:** Base64-decode `evidence/exfil_manifest.txt` and decrypt the RSA PKCS#1 v1.5 ciphertext using the reconstructed private key to recover the flag (`<flag_placeholder>`).

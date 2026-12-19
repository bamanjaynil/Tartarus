---
title: File Carving
slug: file-carving
tags: [steganography, forensics, file-carving, polyglot]
---

# File Carving

## What is file carving?

File carving is the process of recovering complete files from raw byte streams without relying on filesystem metadata (such as file allocation tables, inodes, or directory entries). In digital forensics and CTF steganography challenges, attackers often concatenate hidden files after an image's end marker or embed archives directly inside benign carrier media. File carving locates those embedded payloads strictly by scanning for known binary signatures.

## How it works

Many common file formats begin with a characteristic **magic-byte header** (for example, `89 50 4E 47 0D 0A 1A 0A` for PNG, `50 4B 03 04` for ZIP, or `FF D8 FF` for JPEG) and many end with an explicit **footer** (`49 45 4E 44 AE 42 60 82` for PNG `IEND`, or `FF D9` for JPEG). A carver scans a container file byte by byte, records each header offset, and extracts slices up to the matching footer or declared container length:

```text
Offset 0x0000 ──► [ PNG Header (89 50 4E 47 ...) ]
                  [ Image IDAT chunks ...        ]
Offset 0x2A10 ──► [ PNG IEND Footer (49 45 4E 44 AE 42 60 82) ]
Offset 0x2A18 ──► [ ZIP Header (50 4B 03 04 ...) ]  <-- carved start
                  [ Hidden flag.txt payload ...  ]
Offset 0x2B90 ──► [ ZIP End of Central Directory ]  <-- carved end
```

Notice that standard image viewers stop decoding at `IEND` (`0x2A10`), so the appended archive remains invisible during normal viewing.

## How to detect and extract it

1. **Signature scanning:** Inspect the raw bytes with `binwalk <file>` or `foremost -w -i <file>` (audit-only mode, since `foremost` extracts files by default) to list embedded headers and their byte offsets.
2. **Hex inspection:** Search for well-known signatures (`PK\x03\x04`, `%PDF`, `7z\xBC\xAF`) using a hex viewer or Python script.
3. **Slice extraction:** Once the byte offset is known, extract the hidden file directly using `dd if=carrier.png of=hidden.zip bs=1 skip=<offset>` or `binwalk -e carrier.png`.

One important caveat is **false positives** inside compressed `IDAT` streams or random entropy, so candidates should be verified by checking structural checksums or archive headers after carving.

## Tartarus tool mapping

Tartarus is building its automated steganalysis analyzers under `backend/app/analyzers/`. A **magic-byte / embedded-signature carving analyzer** (pairing container end-of-file boundary checks with signature scanning similar to `binwalk` / `foremost`) detects payloads concatenated after headers or hidden inside unreferenced byte ranges, exposing their offset, detected format, and extracted payload to the analyst.

## Sources

1. CTF101 — [File Formats](https://github.com/osirislab/ctf101/blob/main/docs/forensics/what-are-file-formats.md)
2. Wikipedia — [File carving](https://en.wikipedia.org/wiki/File_carving)
3. ReFirmLabs — [binwalk](https://github.com/ReFirmLabs/binwalk)

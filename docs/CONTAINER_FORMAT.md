# Observed Panasonic UPD Container Format

This is a working description of the G7/G70 and GH4 update files
inspected in this project. It is not a complete formal specification or
updater implementation.

## 1. High-level layout

``` text
0x000  Outer UPD header
0x200  Body start / vendor marker ("panasonic")
0x220  64-byte candidate signature field
0x260  Reserved/zero region in inspected samples
0x2A0  Duplicated inner UPD header
0x2E8  Partition count
0x2EC  Partition directory (92-byte records)
0xA00  GH4 V2.7 payload start
or
0xC00  G7/G70 V2.x payload start
       Concatenated partition payloads
```

The header contains `UPD\\0` at offset zero. The model string appears at
`0x0C`.

## 2. Outer integrity fields

For inspected samples: - `0x3C`: 32-bit little-endian body length, equal
to `file_size - 0x200`. - `0x40`: 32-bit little-endian CRC32. - CRC32 is
computed over `data[0x200:]`. - Stored CRC32 matched the computed CRC32
for inspected G7/G70 and GH4 images.

CRC32 detects accidental corruption. It does not authenticate the update
or prove the candidate signature is valid.

## 3. Directory entry

Record length: `0x5C` (92 bytes).

``` text
+0x00  16 bytes  partition name (NUL-terminated)
+0x10   4 bytes  partition size
+0x14   4 bytes  destination/flash offset candidate
+0x18   4 bytes  flags
+0x1C  32 bytes  hash_a candidate
+0x3C  32 bytes  hash_b candidate
```

All multi-byte integer fields observed in the table are little-endian.

## 4. Flags and candidate IV

-   `0x03`: 18 records in the inspected G7 layout and all 18 records in
    the inspected GH4 layout. Their raw payloads look pseudorandom and
    raw SHA-256 does not match `hash_a`.
-   `0x02`: five records in the inspected G7 layout. Their `hash_b` is
    zero and raw SHA-256 matches `hash_a`.

For flags-`0x03` records, `hash_b[0:16]` is non-zero and `hash_b[16:32]`
is zero in examined G7/GH4 samples. The first 16 bytes are a candidate
IV based on related GM1/GM5 research, not a proven G7/GH4
interpretation.

## 5. Candidate plaintext digest

`hash_a` is a candidate SHA-256 of decoded partition content.

Supporting evidence: - GM1/GM5 research decoder checks decoded component
SHA-256 against its directory field. - G7/GH4 have 32-byte directory
fields in an analogous position. - GH4 and G7 `music` have identical
`hash_a` values despite different raw bytes.

Missing evidence: - a G7 or GH4 decoded component whose SHA-256 matches
`hash_a`; - a traced G7/GH4 digest-verification implementation; - a
model-specific key and validated cipher profile.

## 6. Candidate signature field

The 64 bytes at `0x220` are a candidate signature field. Do not label it
definitively as ECDSA P-256 without verifying it using a model-specific
public key and correct message digest/byte order.

## 7. Safe parser expectations

Any future parser should: - verify file length and outer CRC before
processing; - validate model identifier and expected layout; - bound
partition count and every directory record; - reject overlapping or
out-of-file payload ranges; - preserve raw metadata and exact offsets; -
never repack or flash the update; - label unresolved field meanings as
candidates.

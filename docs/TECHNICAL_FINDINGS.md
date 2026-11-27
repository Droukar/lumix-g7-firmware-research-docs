# Technical Findings

This document records measured observations from the G7/G70 and GH4
firmware-container investigation. File-level facts are separated from
interpretations.

## 1. Samples

  Model       Firmware sample
  ----------- -----------------
  Lumix G7    V2.1
  Lumix G7    V2.2
  Lumix G70   V2.2
  Lumix GH4   V2.7

The GH4 V2.7 image was supplied during the research conversation and
analysed directly. Firmware files are not included in this repository.

## 2. Outer container

### Confirmed observations

-   Files begin with `UPD\\0`.
-   Model identifier appears at offset `0x0C`.
-   Vendor marker `panasonic` appears at `0x200`.
-   A 64-byte field at `0x220` is a candidate signature field.
-   Duplicated inner `UPD` header begins at `0x2A0`.
-   Partition count is stored at `0x2E8`.
-   Partition directory begins at `0x2EC`.
-   Each directory entry is 92 bytes (`0x5C`).
-   Body length at `0x3C` equals file size minus `0x200`.
-   Stored CRC32 at `0x40` matches CRC32 over `data[0x200:]` for
    inspected samples.

The signature interpretation is not cryptographically verified for G7 or
GH4. A 64-byte field at a plausible location is not proof of ECDSA or a
particular byte order.

### Geometry

  Property               G7/G70 V2.x   GH4 V2.7
  -------------------- ------------- ----------
  Partition count                 23         18
  Entry size                92 bytes   92 bytes
  Directory start            `0x2EC`    `0x2EC`
  Payload start              `0xC00`    `0xA00`
  Body start                 `0x200`    `0x200`
  Selector at `0x2C`               3          3
  Selector at `0x34`               3          3

Equal selector values indicate a similar container generation, not
necessarily the same cipher or key.

## 3. Directory record

Observed 92-byte entry:

    Relative offset   Length Observed interpretation
  ----------------- -------- --------------------------------
            `+0x00`       16 Null-terminated partition name
            `+0x10`        4 Partition size
            `+0x14`        4 Flash/destination offset field
            `+0x18`        4 Flags
            `+0x1C`       32 `hash_a` candidate
            `+0x3C`       32 `hash_b` candidate

For flags `0x03`, the first 16 bytes of `hash_b` are non-zero and the
last 16 bytes are zero in inspected G7/GH4 samples. The first 16 bytes
are treated as a **candidate IV** because a related GM1/GM5 format uses
a 16-byte IV from the corresponding directory field. This has not been
proven by decrypting a G7/GH4 partition.

For flags `0x02`, the 32-byte `hash_b` field is zero in inspected G7
images, and raw payload SHA-256 matches the corresponding `hash_a`.

These field names are research labels; their semantics must be validated
against model-specific code or successful plaintext verification.

## 4. G7 / G70 comparisons

-   G7 V2.1 and V2.2 have the same partition geometry.
-   G7 V2.2 and G70 V2.2 have the same partition names, sizes, offsets,
    and flags.
-   Five records marked flags `0x02` are byte-identical between G7 and
    G70.
-   For flags-`0x03` records, `hash_a` matches between G7 and G70 for 16
    of 18 corresponding records; `program` and `eep_adjfix` differ.
-   First 16 bytes of `hash_b` differ between G7 and G70 for all 18
    flags-`0x03` records.
-   Across G7 V2.1 and V2.2, raw payloads differ for all 18 flags-`0x03`
    records. `hash_a` changes for `program`, `postboot1`, `postboot2`,
    `postboot5`, `eep_adjfix`, `osdover`, and `osddata`.
-   Five flags-`0x02` G7 records include `storage`, `avchd_info`,
    `eep_net_a`, `eep_net_b`, and `dummy`.

These comparisons do not establish a shared G7/G70 key or cipher.

## 5. GH4 V2.7 partition layout

  Partition          Size (bytes)   Flash offset
  ---------------- -------------- --------------
  `loader1`                 4,096   `0x00000000`
  `loader2`                32,768   `0x00020000`
  `loader3`                40,960   `0x00040000`
  `dram_sleep`              6,144   `0x00060000`
  `program`             8,388,608   `0x00080000`
  `postboot1`           4,325,376   `0x00880000`
  `postboot2`           6,422,528   `0x00CA0000`
  `postboot3`             131,072   `0x012C0000`
  `postboot4`             131,072   `0x012E0000`
  `postboot5`           1,703,936   `0x01300000`
  `osddata`             7,340,032   `0x014A0000`
  `overlaydata`         4,587,520   `0x01BA0000`
  `koutei_kao`            131,072   `0x02000000`
  `music`               3,538,944   `0x023E0000`
  `eep_activate`            1,024   `0x03F80000`
  `eep_ow_a`              131,072   `0x03FA0000`
  `eep_ow_b`              131,072   `0x03FC0000`
  `eep_adjfix`             49,152   `0x03FE0000`

GH4's layout is not identical to G7. GH4 has `osddata` and
`overlaydata`; the inspected G7 layout has `osdover` and `osddata`.
EEPROM-related records also differ.

## 6. Cross-model `music` observation

  ---------------------------------------------------------------------------------------------------------------------------------
  Property                GH4 V2.7                                                             G7 V2.2
  ----------------------- -------------------------------------------------------------------- ------------------------------------
  Partition               `music`                                                              `music`

  Size                    3,538,944 bytes                                                      3,538,944 bytes

  Directory `hash_a`      `5dcc34ae10f9d7be2150752d7fbf4e7bae58d585ea3b3eeff93e985cf557c723`   Same

  Candidate IV            `90c1eb799cabcfd87bcc7d400d29d9f0`                                   `40b0f170f2529c112b90b54c1916423e`

  Raw payload             Different                                                            Different
  ---------------------------------------------------------------------------------------------------------------------------------

A direct comparison reported no common 16-byte blocks, approximately
50.0095% bit difference, approximately 99.6073% byte difference, and
entropy near 7.99995 bits/byte for both.

The exact full raw-payload SHA-256 values were not retained in the
current notes. Recompute from local firmware files if needed.

### Interpretation

The identical `hash_a` with different raw payloads and candidate IVs is
consistent with both partitions decoding to the same plaintext. It is
not proof. A model-specific decode followed by full SHA-256 comparison
is required.

## 7. Loader comparison: GH4 vs G7

  -----------------------------------------------------------------------
  Partition                    Size    Common distinct        Hamming bit
                                        16-byte blocks         difference
  -------------- ------------------ ------------------ ------------------
  `loader1`                   4,096                  0             49.98%

  `loader2`                  32,768                  0             50.04%

  `loader3`                  40,960                  0             50.19%
  -----------------------------------------------------------------------

GH4 raw loader SHA-256:

  --------------------------------------------------------------------------------------------------------
  Partition                           SHA-256
  ----------------------------------- --------------------------------------------------------------------
  `loader1`                           `c3e8fb2a5290e6814e9511c46d6043c3854a9309993f769ed3f1971883374a29`

  `loader2`                           `f0c3ad53b43935e046af893ba53e117be12ab915defa2e1ffb29631adc2afab3`

  `loader3`                           `5910d3932d3481072e2fec82ebea43a9396b4f8ffb354be0ce543f6d83fadfd1`
  --------------------------------------------------------------------------------------------------------

The data is compatible with independently encrypted or otherwise
pseudorandomized content. It does not identify an algorithm.

## 8. Main partition inspection

-   Large `program` and `postboot` partitions were measured near 7.9999
    bits/byte.
-   4 KiB windows remained high entropy.
-   Printable strings were mostly random noise.
-   Simple gzip, LZMA, and device-tree-like scans did not identify
    validated structures.

These scans did not reveal a plaintext executable or recognizable
compression container. High entropy is not proof of encryption. Generic
entropy/Hamming scans are now low priority.

## 9. Cryptographic hypotheses

The public `flickering-star/lumix-firmware-research` project documents
selector-three GM1/GM5 updates using five-round AES-128-CBC, with
model-specific keys. Its decoder validates decoded component SHA-256
against the directory field.

For G7/GH4: - selector values `3` at `0x2C` and `0x34` match the GM1/GM5
observations; - the candidate IV location resembles the GM1/GM5
directory field; - plaintext hashes have not been verified; - no G7/GH4
key has been recovered; - five-round AES-128-CBC is not established; -
GM1, GM5, and GX9 keys must not be reused.

The 64-byte field at `0x220` is a candidate signature field. G7/GH4
signature scheme, public key, byte order, and verification procedure
remain unconfirmed.

## 10. Hardware and service documentation

The DMC-G7 service manual identifies NAND flash `IC6003`, Venus Engine
`IC6001`, and separate System IC `IC9101`. Its block diagram specifies 1
Gbit NAND and 4 Gbit LP-DDR2.

The service manual section 6 is titled `Service Mode`; section 6.1 is
`Error Code Memory Function`. This is not evidence of a USB RAM-dump
interface.

The exact flash part number was not established. No physical board
inspection has been performed.

## 11. USB research status

The public G97 project documents a vendor USB interface using VID:PID
`04DA:2370`, interface class `ff/a0/b0`, bulk endpoints `0x01` and
`0x82`, and a native dispatcher. The author reports read access to
decrypted RAM on the G97.

This is **not evidence** that the G7 uses the same VID:PID, interface,
service-mode key combination, command framing, memory map, or protocol.

For the G7, only normal USB PC/PTP operation is documented so far. A
G7-specific maintenance protocol remains unknown.

## 12. Current conclusion

The investigation has established a useful structural understanding of
G7/G70 and GH4 update containers. It has not decrypted the firmware. The
strongest next step is to identify the G7's actual USB descriptors and
investigate model-specific service documentation, followed by a bounded
read-only protocol study only if evidence supports it.

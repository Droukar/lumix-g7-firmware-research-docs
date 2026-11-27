# Lumix G7 Firmware Research

Independent, read-only research into the firmware container, boot
partitions, and possible maintenance interfaces of the Panasonic Lumix
DMC-G7 / G70. A Panasonic GH4 firmware image is also used as a
cross-model comparison sample.

> **Status:** the update containers have been structurally analysed. No
> G7 or GH4 partition has been successfully decrypted. No G7-specific
> USB maintenance protocol has been established.

## Goals

-   Understand the Panasonic `UPD` firmware container used by the G7.
-   Document partition metadata and compare G7 firmware versions and
    related Lumix models.
-   Test whether directory metadata (`hash_a`, `hash_b`) has the same
    meaning as in other researched Lumix generations.
-   Investigate whether a read-only USB maintenance path exists on the
    G7.
-   Keep the work reproducible and distinguish observations from
    hypotheses.

The long-term motivation is to investigate whether a future, separately
validated firmware modification could support an NDI-oriented video
workflow. NDI support has **not** been implemented or demonstrated.

## Findings at a glance

-   G7 V2.1, G7 V2.2, G70 V2.2 and GH4 V2.7 use structurally similar
    outer `UPD` containers.
-   The inspected G7 containers contain 23 partition records; the
    inspected GH4 container contains 18.
-   Directory records are 92 bytes. G7 payload starts at `0xC00`; GH4
    payload starts at `0xA00`.
-   Outer CRC32 checks validate for the inspected images.
-   Encrypted-looking records use flags `0x03`; several other G7 records
    use flags `0x02` and their raw SHA-256 matches the directory's
    32-byte field.
-   GH4 and G7 `music` records have the same directory `hash_a` and
    size, but different raw bytes and candidate IVs.
-   G7/GH4 cipher, keys, signature verification profile, and USB
    maintenance protocol remain unknown.

## Repository layout

``` text
.
├── README.md
├── ROADMAP.md
├── SAFETY.md
└── docs/
    ├── CONTAINER_FORMAT.md
    ├── TECHNICAL_FINDINGS.md
    └── RESEARCH_LOG.md
```

## Evidence labels

-   **Confirmed observation** --- directly measured from an inspected
    file or explicitly documented in a source.
-   **Cross-model observation** --- a measured similarity between
    models; it does not prove implementation compatibility.
-   **Hypothesis** --- plausible interpretation requiring a
    discriminating test.
-   **Unknown** --- not established by available evidence.

## Important limitations

-   No plaintext G7 or GH4 firmware partition has been recovered.
-   No model-specific encryption key has been identified for G7 or GH4.
-   The five-round AES-128-CBC profile known from GM1/GM5 research is
    **not established** for G7/GH4.
-   No G7 USB service-mode entry sequence or native maintenance protocol
    has been established.
-   No firmware has been modified, repacked, signed, flashed, or written
    to a camera.

## References

-   [Panasonic DMC-G7 service
    manual](https://fr.ifixit.com/Document/acaV34WMxSbT1gUo/Panasonic-DMC-G7.pdf)
    --- includes Service Mode / Error Code Memory Function (section
    6.1), block diagrams, and service procedures.
-   [Panasonic DMC-G7 user manual,
    French](https://help.na.panasonic.com/wp-content/uploads/2023/04/DMCG7_SQW0393-1_FRE.pdf)
    --- normal USB PC/PTP operation.
-   [flickering-star/lumix-firmware-research](https://github.com/flickering-star/lumix-firmware-research)
    --- public GM1/GM5/GX9 research. Its model-specific cryptographic
    findings must not be assumed to apply to G7/GH4.
-   [HNGSeries/lumix-g97-reverse](https://github.com/HNGSeries/lumix-g97-reverse)
    --- public G97 service USB research; comparison reference only, not
    evidence of G7 compatibility.

## Data handling

Firmware images and extracted binary files are not included. Keep
proprietary firmware, raw dumps, calibration data, credentials, serial
numbers, and private device identifiers out of the public repository.
Publish sanitized metadata and reproducible analysis instead.

Choose a license only for original documentation and code you own. This
repository does not grant rights to redistribute Panasonic firmware,
service manuals, or third-party research code.

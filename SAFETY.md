# Safety and Research Boundaries

This project currently documents offline firmware-file analysis and
preparation for USB descriptor enumeration. It does not provide a
firmware modification or flashing workflow.

## Current permitted scope

-   Offline parsing of firmware update containers.
-   CRC and hash calculations.
-   Partition extraction without modification.
-   Static comparison of files and metadata.
-   Reading public service documentation and public reverse-engineering
    research.
-   USB device/interface descriptor enumeration.
-   Documented, model-specific read-only investigation only after the
    protocol is independently established.

## Out of scope

-   Flashing, updating, repacking, signing, or modifying firmware.
-   Writing to camera RAM or flash.
-   Sending undocumented vendor commands.
-   Reusing service commands from another Lumix model without proof of
    compatibility.
-   Opening or desoldering the camera as part of this current work.
-   Publishing proprietary firmware images, calibration data, raw camera
    dumps, credentials, or serial numbers.

## Why model specificity matters

Panasonic camera generations can share superficial container structures
or USB identifiers while differing in cryptographic keys, cipher
variants, signature keys, memory maps, boot stages, USB service
protocols, and firmware update eligibility checks.

A matching VID/PID, partition size, selector value, or field offset is
not enough to establish compatibility.

## Data handling

Keep firmware images and extracted binary partitions local unless
redistribution rights are independently established. Publish hashes,
sanitized metadata, original parser source, reproducible analysis steps,
and carefully scoped findings.

Do not publish complete proprietary firmware files or sensitive camera
data.

## Stop conditions

Stop and reassess if: - a proposed command may write memory or
persistent storage; - the camera's exact model/build is uncertain; -
protocol framing or response validation is incomplete; - a test can
leave the camera in an unknown state; - a result depends on an
unverified assumption imported from another model.

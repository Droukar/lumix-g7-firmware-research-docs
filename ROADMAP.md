# Roadmap --- Lumix G7 Firmware Research

This roadmap is written in English for the public GitHub repository. It
prioritizes evidence, reproducibility, and read-only investigation.

## Project principles

-   Treat each camera model and firmware build as a separate target.
-   Do not transfer encryption keys, memory addresses, service commands,
    or signature assumptions between models without evidence.
-   Separate observations, hypotheses, and unknowns in every report.
-   Prefer tests with a clear pass/fail result over generic entropy or
    randomness analysis.
-   Keep firmware images, raw dumps, calibration data, and private
    device information out of the public repository.
-   Do not write to camera memory or flash during the current research
    phase.

## Phase 0 --- Documentation and reproducibility

-   [x] Document inspected G7/G70 update-container layout.
-   [x] Document GH4 V2.7 container layout.
-   [x] Record partition directory field offsets and sizes.
-   [x] Record CRC32 validation behavior.
-   [x] Record loader comparison results.
-   [x] Record cross-model `music` metadata match.
-   [ ] Publish sanitized parser output and manifests without firmware
    files.
-   [ ] Add automated tests for bounds checks, directory parsing, CRC
    validation, and malformed inputs.
-   [ ] Record exact tool versions and command lines for reproducible
    results.

**Exit criteria:** another researcher can reproduce structural parsing
results using legally obtained local firmware files without needing
proprietary binaries from this repository.

## Phase 1 --- G7 USB identity and interface inventory

-   [ ] Connect the G7 using a known-good data cable.
-   [ ] Record USB VID/PID, product string, manufacturer string, serial
    exposure (redacted), configurations, interfaces, alternate settings,
    and endpoint descriptors.
-   [ ] Capture the same inventory in normal camera states (powered
    off/on, PC/PTP selection where applicable).
-   [ ] Determine whether a vendor-specific interface appears in any
    documented state.
-   [ ] Compare descriptors with published GM1/GM5/GX9/G97 research.
-   [ ] Keep operations at USB enumeration / descriptor-reading level.

**Non-goals:** no Zadig driver replacement, no vendor command
transmission, no undocumented key combinations, and no memory writes.

**Exit criteria:** a model-specific, reproducible USB inventory for the
G7 and a clear statement of whether a candidate maintenance interface is
exposed.

## Phase 2 --- Service-mode documentation research

-   [ ] Review the G7 service manual's Service Mode and Error Code
    Memory Function sections.
-   [ ] Review model suffix and regional variants relevant to the
    physical camera.
-   [ ] Search for official service fixture documentation and
    board-level diagrams.
-   [ ] Identify whether the manual documents any USB service interface,
    diagnostic transport, or memory acquisition path.
-   [ ] Distinguish diagnostic functions from normal USB PC/PTP
    behavior.

**Exit criteria:** documentary evidence either supports a specific G7
service-interface hypothesis or rules out the currently considered
route.

## Phase 3 --- G7-specific read-only protocol validation

Proceed only if Phase 1 and Phase 2 provide model-specific evidence for
a service interface.

-   [ ] Identify the exact interface and endpoint roles.
-   [ ] Document the protocol from G7-specific sources.
-   [ ] Establish framing, lengths, checksums, response handling, and
    error behavior from evidence.
-   [ ] Define a minimal read-only test with a known, non-sensitive
    target.
-   [ ] Validate repeatability and ensure no state-changing operation is
    invoked.
-   [ ] Stop if the protocol cannot be distinguished from a
    write-capable or unsafe path.

**Exit criteria:** a minimal, repeatable, read-only operation with a
known expected result, or a documented conclusion that no safe software
path is established.

## Phase 4 --- Plaintext verification and cryptographic profile

-   [ ] Continue to treat `hash_a` as a candidate plaintext digest, not
    a confirmed semantic.
-   [ ] Use a model-specific, independently validated read-only
    acquisition or documented decoder.
-   [ ] Test the GH4/G7 `music` hypothesis first because both directory
    entries share `hash_a` and size.
-   [ ] Validate a candidate cipher only by reproducing the complete
    plaintext digest.
-   [ ] If a candidate key is found, validate it against multiple
    independent partitions and builds.
-   [ ] Keep G7, G70, GH4, GM1, GM5, and GX9 profiles separate until
    evidence proves otherwise.
-   [ ] Verify signature semantics independently from component
    decryption.

**Exit criteria:** at least one partition is decoded and its complete
SHA-256 matches the corresponding directory field; ideally multiple
partitions and firmware versions also validate.

## Phase 5 --- Firmware architecture and runtime understanding

Only after reliable plaintext or a verified read-only runtime
acquisition is available:

-   [ ] Identify executable format and CPU architecture from binary
    evidence, not marketing descriptions.
-   [ ] Map boot stages and partition roles.
-   [ ] Identify memory regions and runtime mappings from model-specific
    code or documentation.
-   [ ] Trace cryptographic key initialization and consumers.
-   [ ] Trace update eligibility and signature-verification logic
    without changing it.
-   [ ] Record negative controls and alternative explanations.

**Exit criteria:** a documented G7-specific boot/update model with
source-backed addresses and call relationships.

## Phase 6 --- NDI feasibility study

This phase is exploratory and does not imply that NDI can be added to
the camera.

-   [ ] Determine whether the G7 has sufficient network hardware and
    firmware support for an NDI transport.
-   [ ] Evaluate bandwidth, latency, encoding format, and available
    interfaces.
-   [ ] Compare an in-camera implementation with an external
    bridge/capture-device architecture.
-   [ ] Identify licensing, protocol, and resource constraints.
-   [ ] Prefer an external capture/bridge solution if the camera cannot
    safely or realistically host NDI.

**Exit criteria:** a feasibility report with a defensible architecture
recommendation. No firmware patch is required.

## Phase 7 --- Future modification research (out of current scope)

This is explicitly **not** part of the current read-only investigation.

Any future firmware modification would require a separate risk review,
exact model/build identification, verified backups, a complete
understanding of update authentication and recovery, and a controlled
test plan. This roadmap does not provide a flashing or writing
procedure.

## Current priority order

1.  Complete the G7 USB descriptor inventory.
2.  Review the exact G7 service-manual sections and identify whether a
    vendor service interface is documented.
3.  Build a reproducible, read-only evidence trail.
4.  Revisit the `music` cross-model hypothesis only when a valid
    G7/GH4-specific decoding or plaintext control exists.
5.  Keep NDI feasibility as a separate systems-engineering question.

## Definition of done

The research is considered successful even if it concludes that no safe
G7 service interface or practical in-camera NDI path exists. A clear
negative result backed by reproducible evidence is preferable to an
unverified key, guessed memory map, or risky firmware modification.

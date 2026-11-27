# Research Log

Chronological summary of work completed so far. Dates are approximate
where the conversation did not record an exact date.

## Phase 1 --- G7/G70 update-container parsing

Inspected G7/G70 `.bin` update containers and Windows self-extracting
`.exe` wrappers. Identified the `UPD\\0` header and duplicated inner
header, validated body length and CRC32, parsed 23 partition records,
and compared G7 V2.1, G7 V2.2, and G70 V2.2.

Findings: - G7/G70 V2.x payload begins at `0xC00`. - Five flags-`0x02`
partitions are raw-hash verifiable and byte-identical between G7 and
G70. - Eighteen flags-`0x03` records have high-entropy raw payloads. -
Candidate `hash_b` IV bytes differ across G7/G70 and G7 firmware
versions. - `hash_a` matches for 16/18 corresponding encrypted-looking
G7/G70 records.

Local scripts included `compare_metadata.py`,
`compare_all_partitions.py`, `analyze_hash_b.py`,
`extract_main_partitions.py`, `compare_main_partitions.py`,
`inspect_partition_edges.py`, `audit_g7_iv_candidates.py`,
`compare_partition_metadata.py`, and `group_partition_fingerprints.py`.
These were investigation scripts, not a published validated package.

## Phase 2 --- Entropy and binary-structure inspection

Measured entropy of main partitions and 4 KiB windows; scanned printable
strings and common compression/container signatures; compared byte
distributions and Hamming distances.

Findings: - Large `program` and `postboot` partitions were near 8
bits/byte. - Window entropy remained high. - No validated plaintext
executable, gzip/LZMA stream, or device-tree-like structure was
identified. - Loader data looked pseudorandom under tests performed.

Decision: stop generic entropy/Hamming scans. They do not identify a
cipher or recover a key.

## Phase 3 --- Loader comparison

G7 loader sizes: - `loader1`: 4,096 bytes. - `loader2`: 32,768 bytes. -
`loader3`: 40,960 bytes.

Across G7 V2.1, G7 V2.2, and G70 V2.2 comparisons, no common 16-byte
blocks were found in tested alignments; Hamming distances were
approximately 50%.

GH4 V2.7 loader extraction: - `loader1`:
`c3e8fb2a5290e6814e9511c46d6043c3854a9309993f769ed3f1971883374a29` -
`loader2`:
`f0c3ad53b43935e046af893ba53e117be12ab915defa2e1ffb29631adc2afab3` -
`loader3`:
`5910d3932d3481072e2fec82ebea43a9396b4f8ffb354be0ce543f6d83fadfd1`

GH4 vs G7:

  Loader      Common 16-byte blocks   Hamming difference
  --------- ----------------------- --------------------
  loader1                         0               49.98%
  loader2                         0               50.04%
  loader3                         0               50.19%

Decision: no direct loader reuse or common plaintext was established.
Loader analysis is lower priority.

## Phase 4 --- GH4 V2.7 comparison

Inspected a supplied GH4 V2.7 firmware image, validated its outer CRC32,
parsed 18 entries, and compared it with G7 V2.2.

GH4 facts: - File size: 37,099,008 bytes (`0x2361600`). - SHA-256:
`e75fb8237ff2de4d1e8d970de8eb8e563e9756939b3320849f1c9017f4d956c0`. -
Body starts at `0x200`. - Body length field: `0x2361400`. - Partition
count: 18. - Directory start: `0x2EC`. - Record size: 92 bytes. -
Payload begins at `0xA00`. - CRC32 at `0x40` matches CRC32 over
`data[0x200:]`. - Vendor marker `panasonic` at `0x200`. - Candidate
signature bytes at `0x220`. - Inner duplicated header at `0x2A0`.

GH4 and G7 share the observed outer layout generation and selector
values (`3` at `0x2C` and `0x34`), but partition inventories differ.

## Phase 5 --- `music` cross-model comparison

GH4 V2.7 and G7 V2.2 both contain a `music` partition of 3,538,944
bytes. Both directory entries have this `hash_a`:

``` text
5dcc34ae10f9d7be2150752d7fbf4e7bae58d585ea3b3eeff93e985cf557c723
```

Candidate IV values:

``` text
GH4: 90c1eb799cabcfd87bcc7d400d29d9f0
G7 : 40b0f170f2529c112b90b54c1916423e
```

Raw payloads differ, no common 16-byte blocks were found, and bit
difference was approximately 50.0095%.

Interpretation: consistent with the same plaintext component being
encrypted separately, but not proven.

## Phase 6 --- External reverse-engineering references

The public `flickering-star/lumix-firmware-research` repository contains
a GM1/GM5 UPD parser, five-round AES-128-CBC implementation, and decoder
that validates component SHA-256. Its documentation warns that other
models need their own cryptographic profiles. GM1/GM5 keys are
model-specific and are not G7/GH4 candidates.

The public `HNGSeries/lumix-g97-reverse` repository documents a G97
service USB mode, VID:PID `04DA:2370`, interface class `ff/a0/b0`, bulk
endpoints `0x01` and `0x82`, and read operations. The author reports a
limit of roughly 40--60 reads per power cycle. This is a G97 result
only.

## Phase 7 --- G7 service documentation

The DMC-G7 service manual includes section 6, `Service Mode`, and
section 6.1, `Error Code Memory Function`. Its block diagram identifies
NAND flash IC6003, Venus Engine IC6001, and separate System IC IC9101;
it specifies 1 Gbit NAND and 4 Gbit LP-DDR2.

The exact flash part number and a G7 USB memory-read protocol were not
established. No physical disassembly has been performed.

## Phase 8 --- Current status

Established: - outer UPD structure and CRC behavior for inspected
samples; - G7/G70 and GH4 partition directory geometry; - cross-model
`music` metadata match; - GH4/G7 loader comparison results; - relevant
GM1/GM5 and G97 public research references.

Not established: - G7/GH4 encryption algorithm or keys; - whether
`hash_a` is plaintext SHA-256 on these models; - G7/GH4 signature
algorithm and verification key; - G7 service USB mode, endpoints, or
command protocol; - any NDI-capable firmware modification.

Next immediate action: once a suitable USB cable is available, record
the G7's USB descriptors in its normal state. Do not install replacement
drivers or send vendor commands at this stage.

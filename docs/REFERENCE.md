# Worklidar — WorkLiDAR-201 Collection

**Research tools for RS-Helios-16P LiDAR acquisition, operator annotation, tracking, replay and dataset inspection.**

[![Dataset on Zenodo](https://img.shields.io/badge/Dataset-Zenodo-2563eb)](https://zenodo.org/records/24318284)
![Node.js 20 or newer](https://img.shields.io/badge/Node.js-20%2B-43853d)
![Release 1.0.0](https://img.shields.io/badge/Release-1.0.0-7c3aed)

Worklidar provides a terminal-based workflow for collecting calibrated LiDAR measurements and keeping full-scene point clouds, operator activity labels, participant bindings and recording events together. It also provides tools to inspect existing recordings, check file integrity, review takes and reconstruct point clouds from raw packets.

The associated dataset is available at **[Zenodo record 24318284](https://zenodo.org/records/24318284)**. Download the recordings separately; participant data and private identity templates are not bundled with the code.

> **Release context:** this command-line interface was prepared after collection. Historical recordings were acquired through a web interface connected to the underlying decoder and recorder. The supplied `provenance.json` documents the source versions and refactor. Live physical-sensor validation of this refactored CLI is not claimed by the synthetic tests.

## Contents

- [Project overview](#project-overview)
- [Processing pipeline](#processing-pipeline)
- [Dataset and recorded distribution](#dataset-and-recorded-distribution)
- [Requirements and quick start](#requirements-and-quick-start)
- [Recording format](#recording-format)
- [Configuration reference](#configuration-reference)
- [Live acquisition](#live-acquisition)
- [Inspection, review and replay](#inspection-review-and-replay)
- [Tracking and annotation semantics](#tracking-and-annotation-semantics)
- [Verification](#verification)
- [Troubleshooting](#troubleshooting)
- [Repository structure](#repository-structure)
- [Licensing and citation](#licensing-and-citation)

## Project overview

| Item | Details |
| --- | --- |
| Project | Worklidar / WorkLiDAR-201 Collection |
| Code version | 1.0.0 |
| Sensor | RS-Helios-16P |
| Runtime | Node.js 20 or newer |
| Third-party runtime packages | None |
| Interface | Command-line tools and JSON operator commands |
| Activity labels in supplied audit | Standing, sitting, walking and lying |
| Main exported geometry | Calibrated, full-scene point clouds |
| Dataset location | [Zenodo](https://zenodo.org/records/24318284) |

| Capability | What it provides |
| --- | --- |
| Packet decoding | Calibration handling and single-/dual-return decoding |
| Acquisition | UDP collection, take duration, pause/resume and raw recording |
| Annotation | Operator activity labels, participant metadata, notes and track binding |
| Tracking | Automatic track geometry and heuristic posture proposals |
| Inspection | Class counts, participant counts, review states and missing bindings |
| Integrity audit | CSV/JSONL agreement, binary file structure and optional finite-value checks |
| Replay | Reconstructed point clouds from a recorded take's PCAP and calibration |

## Processing pipeline

![Worklidar processing pipeline](figures/pipeline.svg)

**Figure 1.** Conceptual acquisition and inspection pipeline derived from the software. Automatic tracking produces proposals; operator activity labels are stored separately. The figure is an architecture illustration, not a measured experimental result.

## Dataset and recorded distribution

| Resource | Location / scope |
| --- | --- |
| Associated dataset | https://zenodo.org/records/24318284 |
| Local input | Extracted recording directory supplied through `--data` or `--take` |
| Code archive | Source, configuration, synthetic tests and documentation |
| Participant recordings | Download separately from the dataset deposit |
| Private identity weights | Not included |

The following counts come from **`verification.json` supplied with the release**. They describe the audited local collection recorded in that manifest; they have not been independently verified against the current Zenodo deposit.

| Activity | Recorded frames | Share of audited frames |
| --- | ---: | ---: |
| Standing | 7,496 | 25.22% |
| Sitting | 7,369 | 24.79% |
| Walking | 7,434 | 25.01% |
| Lying | 7,425 | 24.98% |
| **Total** | **29,724** | **100.00%** |

| Audit property | Recorded value |
| --- | ---: |
| Takes | 201 |
| Participant IDs represented | 1 (`P01`) |
| Takes marked accepted | 201 |
| Frames with missing track binding | 673 |
| Structural audit issues reported | 0 |

![Activity distribution](figures/activity-distribution.svg)

**Figure 2.** Activity-frame counts from the supplied verification manifest. The audit checks file and metadata consistency; an accepted review state and zero structural issues do not establish joint-level or tracking ground-truth accuracy.

## Requirements and quick start

| Use case | Requirements |
| --- | --- |
| Tests and CLI help | Node.js 20+; no sensor or dataset required |
| Summary and audit | Extracted dataset recordings |
| Replay | A take containing compatible `raw.pcap` and `calibration.json` |
| Live collection | RS-Helios-16P, configured IPv4 interface, available UDP ports and valid DIFOP calibration |

Run commands from the repository root:

```sh
node --version
node --test
node bin/worklidar.js --help
```

Inspect a downloaded dataset:

```sh
node bin/worklidar.js summary --data "C:/path/to/extracted-dataset"
node bin/worklidar.js audit --data "C:/path/to/extracted-dataset"
```

Replace example paths with your local directories. No `npm install` step is needed because the package has no third-party runtime dependencies.

## Recording format

![Recording structure](figures/recording-structure.svg)

**Figure 3.** Files stored together for each acquisition take.

```text
data/
└── take-EXAMPLE/
    ├── raw.pcap
    ├── point_clouds/
    │   ├── frame-0000001.pcd
    │   └── ...
    ├── frames.jsonl
    ├── labels.csv
    ├── events.jsonl
    ├── calibration.json
    ├── workstation_zones.json
    ├── session.json
    ├── acquisition_config.json   # Added by this CLI
    └── frame_index.bin           # Optional
```

| File | Contents | Interpretation |
| --- | --- | --- |
| `raw.pcap` | Original UDP payloads with reconstructed IPv4/UDP headers | Classic PCAP, LINKTYPE_RAW 101 |
| `point_clouds/*.pcd` | Binary little-endian float32 `x`, `y`, `z`, `intensity` | Full scene; coordinates in metres |
| `frames.jsonl` | Per-sampled-frame annotations and automatic metadata | One JSON record per line |
| `labels.csv` | Tabular frame labels and metadata | Checked against JSONL during audit |
| `events.jsonl` | Start, pause, resume, label changes, binding changes and stop | Operator/acquisition event history |
| `calibration.json` | Calibration snapshot | Required for calibrated replay |
| `workstation_zones.json` | Room/workstation zone definitions | Context for spatial analysis |
| `session.json` | Session, conditions, diagnostics and review status | Take-level metadata |
| `acquisition_config.json` | Effective CLI configuration | Historical takes may omit this file |
| `frame_index.bin` | Optional frame index | Historical takes may omit this file |

Coordinates are rounded to 1 mm by the decoder. This rounding is not a claim of 1 mm sensor accuracy. Timestamps are host receive times at millisecond resolution and are not hardware-synchronized acquisition times. PCD export occurs before background removal and person cropping.

## Configuration reference

Copy `config/session.example.json` to your own session configuration, then edit the interface and recording metadata.

| Setting | Example / default | Purpose |
| --- | --- | --- |
| `datasetName` | `Worklidar` | Dataset identifier for new recordings |
| `room` | `LPRI-Lab` | Recording location label |
| `bindAddress` | `192.168.1.64` | Local IPv4 address of the sensor-facing interface |
| `msopPort` | `6699` | Measurement UDP port |
| `difopPort` | `7788` | Calibration/configuration UDP port |
| `tracking.profile` | `collection-v1` | Automatic tracker profile |
| `tracking.warmupFrames` | `30` | Empty-scene background initialization |
| `tracking.voxelSize` | `0.32` m | Background voxel size |
| `tracking.clusterCell` | `0.45` m | Clustering cell size |
| `tracking.floorZ` | `-0.72` m | Floor cutoff in the sensor coordinate frame |
| `tracking.maxRange` | `45` m | Analysis radius; not a validated pose-estimation range |
| `take.duration` | `30` s | Unpaused recording duration |
| `take.sampleHz` | `5` | Requested PCD sampling rate; supported options: 1, 2, 5, 10 Hz |
| `take.trackId` | `null` | Optional selected participant track |
| `take.consent` | `false` | Must reflect actual agreement before recording |

| Annotation field | Meaning |
| --- | --- |
| `participant`, `session`, `day` | Participant pseudonym and session identifiers |
| `activity`, `repetition` | Operator activity label and repetition index |
| `destination`, `orientation`, `distance` | Recording context |
| `clothing`, `occlusion`, `notes` | Conditions and operator observations |

The sampling rate is an upper bound: exports must coincide with reconstructed frames. Repetition indices accepted by inherited v1 validation range from 1 to 1000; they are metadata indices rather than a limit on the number of recordings.

## Live acquisition

1. Configure the sensor-facing interface and UDP destination to match your session file.
2. Ensure the configured ports are available and participant consent is recorded correctly.
3. Start the collector, then keep the scene empty during background initialization.
4. Wait for the `ready` JSON event after calibration and warmup.
5. Inspect current tracks, select the participant binding and begin a take.

```sh
node bin/worklidar.js collect --config config/session.example.json --out data
```

The CLI accepts one JSON command per line:

| Operation | Example | Effect |
| --- | --- | --- |
| Inspect status | `{"op":"status"}` | Reports calibration, tracks and active take |
| Start | `{"op":"start","trackId":7}` | Starts a take with the selected track |
| Add note | `{"op":"mark","note":"Reached marked position"}` | Stores an operator event |
| Pause | `{"op":"pause"}` | Pauses the take's active duration |
| Resume | `{"op":"resume"}` | Resumes the paused take |
| Change label | `{"op":"label","activity":"walking"}` | Updates the operator activity label |
| Rebind | `{"op":"bind","trackId":12}` | Changes the selected track |
| Stop | `{"op":"stop"}` | Saves the active take |
| Quit | `{"op":"quit"}` | Stops collection and closes sockets |

Track IDs above are examples. Choose an ID reported by `status`, and recheck it after occlusion or ID changes. To record a full scene without a participant binding, use `trackId:null`.

To start one take automatically after readiness:

```sh
node bin/worklidar.js collect --config config/session.example.json --out data --auto-start --timeout 60
```

`--timeout 60` limits waiting for calibration/start; take duration remains controlled by `take.duration`. Raw packets continue through pause intervals. A `.acquisition.lock` prevents concurrent collectors from using the same output directory; incomplete takes are retained and flagged after interruption.

## Inspection, review and replay

| Command | Purpose | Writes recording data? |
| --- | --- | --- |
| `summary` | Counts labels, participants, review states and missing bindings | No |
| `audit` | Checks metadata agreement, PCD counts and binary layouts | No |
| `audit --deep` | Also checks every stored float for non-finite values | No |
| `review` | Sets a take's review decision and notes | Yes, review metadata |
| `replay` | Reconstructs PCD files in a new output directory | Writes new outputs |

```sh
node bin/worklidar.js summary --data data
node bin/worklidar.js audit --data data
node bin/worklidar.js audit --data data --deep
node bin/worklidar.js review --take data/take-EXAMPLE --decision accepted --notes "Checked against reference notes"
node bin/worklidar.js replay --take data/take-EXAMPLE --out replay-output --hz 5
```

Review decisions are `accepted`, `pending` or `flagged`. Audit failures populate `issues` and return a nonzero exit status. Summary counts per-frame operator labels, including changes within mixed-activity takes.

Replay supports the classic PCAP format produced by this recorder, rather than arbitrary vendor captures or PCAPNG. It includes packets collected during pauses. A take can start mid-revolution, its first reconstructed cloud can be incomplete and its trailing incomplete revolution is discarded. Sampling boundaries can differ by milliseconds.

**Use the released PCD/annotation pairs for labelled experiments.** Raw packets alone cannot recover pre-capture background history, original track IDs or manual annotations. Replay does not attach potentially misaligned labels to reconstructed frames.

## Tracking and annotation semantics

| Data source | Meaning | Recommended interpretation |
| --- | --- | --- |
| Operator activity | Activity entered by the collector operator | Activity annotation, subject to dataset review |
| Operator participant ID | Participant pseudonym configured for the take | Participant metadata |
| Track binding | Selected automatic track for the participant | Association that may need correction after occlusion |
| Automatic geometry | Estimated track position, extent and related features | Algorithm output requiring validation |
| Automatic posture | Geometry-based heuristic | Proposal, not skeletal joint ground truth |
| Predicted identity | Optional model inference | Unknown when private templates are absent |

| Profile | Description |
| --- | --- |
| `collection-v1` | Collection-era tracker associated with source revision `13323da` |
| `guarded-v1` | Later tracker with geometry checks before posture and identity inference |

Profiles affect automatic metadata rather than calibrated full-scene point coordinates. Later guarded records identify `original-geometry-v1-guarded`; early records may lack `automatic.analytics.postureModel`. Optional identity inference uses `--identity-model FILE`. Live posture heuristics are separate from any independently trained activity benchmark.

## Verification

```sh
node --test
```

| Test area | Checks |
| --- | --- |
| Decoder parity | Single- and dual-return coordinates against reference functions |
| Calibration | Required calibration, malformed packets and snapshot reuse |
| Persistence | PCD/PCAP writing, labels, pauses and review metadata |
| Corruption detection | Truncated PCAP and PCD payloads |
| CSV handling | Escaped quotations and comma-containing values |
| End-to-end CLI | Synthetic UDP acquisition, automatic stop, audit, review and replay |

The latest local code verification completed with **8 tests passing and 0 failures**. Synthetic fixtures contain no participant data. The supplied `verification.json` also records a historical structural audit of 201 takes and 29,724 frames, plus replay comparison on an existing physical-sensor recording.

| Historical replay check | Recorded result |
| --- | ---: |
| Raw packets read | 22,530 |
| Complete decoded callbacks | 300 |
| Original PCD files | 150 |
| Byte-identical original PCD matches | 149 |
| Unmatched original frame | `frame-0000001.pcd` |

Clip boundaries, missing pre-roll and callback timing explain why exact replay is not guaranteed. These historical results are reported from the manifest; they were not rerun for this documentation update. The CLI's synthetic tests do not establish independent live physical-sensor validation.

## Troubleshooting

| Symptom | Check / action |
| --- | --- |
| No `ready` event | Check sensor destination, local `bindAddress`, UDP ports and valid DIFOP calibration |
| Background contains the participant | Restart background initialization with the scene empty |
| Address or port binding error | Use an IPv4 address assigned to the sensor interface and free the configured ports |
| Output directory locked | Confirm no collector is running before removing a stale `.acquisition.lock` |
| Missing participant track | Inspect `status` and rebind after occlusion; full-scene data can still exist |
| Audit returns nonzero | Read the reported `issues`; use deep audit when finite-value checking is needed |
| Replay differs from original PCDs | Check clip boundaries and sampling; retain original labelled pairs |
| Predicted identity is unknown | Private identity templates are not bundled |

## Repository structure

```text
.
├── README.md
├── package.json
├── DATASET_FORMAT.md
├── LICENSE_NOTICE.txt
├── provenance.json
├── verification.json
├── SHA256SUMS.txt
├── .github/workflows/tests.yml
├── bin/worklidar.js
├── config/session.example.json
├── docs/figures/
│   ├── pipeline.svg
│   ├── activity-distribution.svg
│   └── recording-structure.svg
├── src/
│   ├── acquire.js
│   ├── decoder.js
│   ├── recorder.js
│   ├── pcap.js
│   ├── inspect.js
│   ├── replay.js
│   ├── tracker.js
│   ├── tracker_guarded.js
│   ├── classification.js
│   └── identity.js
└── tests/
```

| Module | Role |
| --- | --- |
| `bin/worklidar.js` | CLI command dispatch and options |
| `src/acquire.js` | UDP collection, readiness and operator commands |
| `src/decoder.js` | Calibration and packet-to-point-cloud decoding |
| `src/recorder.js` | Recording lifecycle and output serialization |
| `src/pcap.js` | Recorded packet parsing |
| `src/inspect.js` | Summary, integrity audit and review |
| `src/replay.js` | Point-cloud reconstruction from recorded packets |
| `src/tracker*.js` | Collection and guarded tracker profiles |
| `src/classification.js` | Geometric posture classification helpers |
| `src/identity.js` | Optional identity inference |

The physical sensor name `RS-Helios-16P`, internal decoder identifiers and historical `helioswork-1.0` schema are retained for accuracy and compatibility. Historical manifests preserve their original names and command paths.

## Licensing and citation

A software license has not yet been selected; see `LICENSE_NOTICE.txt`. Dataset access and reuse terms are separate and should be checked on the [Zenodo record](https://zenodo.org/records/24318284).

For the dataset, use the authors, title, version, year and persistent identifier supplied by Zenodo. For software references, identify **Worklidar acquisition scripts, version 1.0.0**, together with the repository URL and commit used. This package does not assign a software DOI or author list.

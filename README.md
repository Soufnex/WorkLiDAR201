# Worklidar | WorkLiDAR-201 Collection

**LiDAR recordings and research tools for standing, walking, sitting and lying activity analysis.**

**[Dataset on Zenodo](https://zenodo.org/records/24318284)** · Node.js 20+ · Code release 1.0.0

Worklidar collects calibrated RS-Helios-16P point clouds with operator activity labels, participant metadata and automatic track proposals. The code supports acquisition, annotation, inspection, integrity checks and raw-packet replay. Historical data were recorded through a web interface; this release provides a later command-line refactor.

| Collection summary | Details |
| --- | --- |
| Takes / sampled frames | 201 / 29,724 |
| Recorded participant | P01 |
| Activities | Standing, walking, sitting, lying |
| Sensor / exported geometry | RS-Helios-16P / full-scene XYZ + intensity |
| Included code | Decoder, recorder, tracker, audit and replay tools |
| Recordings | Download separately from Zenodo |

*Collection counts come from the supplied `verification.json` audit record; the current Zenodo deposit was not independently re-audited.*

## From full scene to a person-focused view

![Full-scene cloud, track-guided spatial selection and person-focused profile](docs/figures/spatial-selection.png)

**Figure 1.** A full-scene point cloud, the selected track region and its person-focused profile. Colours in the profile represent sensor-frame height. The illustrated spatial selection is a derived view; the recorder saves full-scene PCD files.

![Standing, walking, sitting and lying point-cloud examples](docs/figures/activity-examples.png)

**Figure 2.** Example profiles for the four activities. Horizontal axes vary between X and Y offsets as labelled in each panel; vertical axes show sensor-frame Z. These are sparse point-cloud views, not annotated skeletal joints.

## Annotation and recording structure

![Relationship between frame metadata, operator fields, automatic outputs, PCD files and CSV labels](docs/figures/annotation-schema.png)

**Figure 3.** One illustrated frame links `frames.jsonl` to its PCD file and CSV labels. Operator fields remain distinct from automatic outputs. The example has `groundTruthGeometryVerified: false`; automatic geometry must not be treated as verified geometric ground truth.

| File | Contents |
| --- | --- |
| `raw.pcap` | Recorded sensor UDP payloads in classic PCAP |
| `point_clouds/*.pcd` | Binary float32 X, Y, Z and intensity |
| `frames.jsonl`, `labels.csv` | Frame annotations, track binding and metadata |
| `events.jsonl` | Recording and operator event history |
| `calibration.json`, `session.json` | Calibration and session context |

![Additional point-cloud profile examples from selected takes](docs/figures/profile-examples.png)

**Figure 4.** Additional sparse profiles shown in X-Z and Y-Z projections. Point counts and sampled-frame identifiers appear in the supplied panels. Colour represents sensor-frame Z, not confidence or predicted activity.

## Run the tools

From the repository root, with Node.js 20 or newer:

```sh
node --test
node bin/worklidar.js summary --data "PATH/TO/DATASET"
node bin/worklidar.js audit --data "PATH/TO/DATASET"
node bin/worklidar.js replay --take "PATH/TO/TAKE" --out replay-output --hz 5
```

For live collection, edit `config/session.example.json` with your interface, recording metadata and actual consent status, then run:

```sh
node bin/worklidar.js collect --config config/session.example.json --out data
```

Wait for calibration and the `ready` event after empty-scene warmup. No third-party runtime packages are required. **Eight automated tests passed** on the prepared code; synthetic tests do not establish independent live-sensor validation.

See [the detailed reference](docs/REFERENCE.md) and [recording format](DATASET_FORMAT.md) for configuration, operator commands and replay limitations. Original PCD/annotation pairs remain the labelled data; replay cannot reconstruct manual labels or historical tracker state.

**Citation and reuse:** use the citation and dataset terms on [Zenodo](https://zenodo.org/records/24318284). For code, identify Worklidar v1.0.0 and the repository commit used. Software licensing is recorded in `LICENSE_NOTICE.txt`; no software DOI has been assigned.

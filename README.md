# Traffic counting and car color from one roadside camera

AAI-521 Applied Computer Vision · Team 2 · Tushar Kumar, Obinna Edeh, Juan Norena

Counting traffic from video usually means a person replaying the footage and marking every car. This project asks whether a camera pipeline can produce that count, plus one category a reviewer can check by eye, body color, closely enough to agree with an independent manual tally.

**Research question:** How closely do automated counts of passing cars, overall and by color, agree with an independent manual tally?

## Results

Saved outputs of [Traffic_Detection_Merged.ipynb](Traffic_Detection_Merged.ipynb), evaluation interval 105.31 to 150.45 s (last 30% of the clip).

| Measure | Result |
| --- | ---: |
| Manual count | 45 |
| Automated count | 43 |
| Signed count difference | -2 cars |
| Relative count error | 4.44% |
| Automated count over the full clip | 138 |
| Precision / recall / F1 (provisional) | 100% / 95.56% / 97.73% |
| RGB baseline color accuracy | 37.21% (16 of 43) |
| Cosmos Reason 2 color accuracy | 67.44% (29 of 43) |

Event-level metrics pair automated and manual crossings by time within 3 s. The evaluation flags ambiguous pairs, so these figures stay provisional until the pairs are checked against the annotated video. Cosmos labels most red cars gray (7 of 9). Details: [detection, tracking and counting report section](reports/detection_tracking_counting.md).

## Repository layout

| Path | Contents |
| --- | --- |
| `Traffic_Detection_Merged.ipynb` | Final notebook: setup, data preparation and split, detection and tracking, color classification, evaluation, with saved outputs |
| `crossings.py` | Detection, tracking and first-crossing counter (also embedded in the notebook) |
| `test_crossings.py` | Five regression tests for crossing geometry and run exports |
| `manual_tally_105_150.csv` | Independent manual tally: `manual_id`, `time_seconds`, `color` |
| `reports/` | Report sections |
| `requirements.txt` | Python packages |
| `traffic-detection draft.ipynb` | Earlier starter notebook, kept for history |

## Method

1. **Data and split** (Tushar). One fixed roadside clip, 1920 × 1080, about 29.97 fps, 4,509 frames, 150.45 s. Frames 0 to 2,704 are for development, 2,705 to 3,155 are a gap, and 3,156 to 4,508 are for evaluation. All timestamps use the original video clock.
2. **Detection and tracking** (Obinna). YOLO11n, car class only, confidence 0.25. ByteTrack keeps one ID per car across frames.
3. **Counting** (Obinna). A car counts once, at its first crossing of the finite line from (0, 500) to (900, 500), in either direction. The bottom-center of the box is the anchor, a 3-pixel margin absorbs jitter, and anchors more than 30 frames apart cannot make a crossing. The crossing time is interpolated between the two anchors.
4. **Color** (Tushar). Up to three recent crops per car. An RGB baseline (median of a fixed patch, nearest of seven reference paints within distance 80) is compared with Cosmos Reason 2 (`nvidia/Cosmos-Reason2-2B`). A strict majority sets the label; ties become `uncertain`; silver maps to gray.
5. **Evaluation** (Juan). Matching first maximizes the number of automated-to-manual pairs within 3 s, then minimizes total time distance. Color plays no part in matching.

## Run it

1. Open `Traffic_Detection_Merged.ipynb` in Google Colab with a GPU runtime (needed for Cosmos; detection and the baseline run on CPU).
2. Install packages with the first cell, or locally with `pip install -r requirements.txt` plus a PyTorch build for your machine.
3. Place the project video at the path set in `VIDEO_PATH`. The clip is not in the repository because of its size. It is the Pexels clip [Cars on highway](https://www.pexels.com/video/cars-on-highway-854671/), and the exact file used for evaluation is shared in the team Slack as a zip. Check that the notebook reports 4,509 frames before evaluating.
4. Set `HF_TOKEN` in Colab secrets for the Cosmos model, then run the cells in order. Each run writes a new folder under `traffic_outputs/` with `annotated.mp4`, `crossings.csv`, `crops/`, `summary.json` and the evaluation tables.

Run the tests with `python -m unittest -v test_crossings`. They use a synthetic clip and controlled detections, so they check the counting and export code, not detector accuracy on traffic.

## Limitations

Results hold for one clip, one camera view and one counting line. The split is a temporal holdout inside that view, not a test on new footage. Event-level metrics depend on time-only matching. The notebook declares its settings frozen but cannot show that this happened before evaluation output was seen. The annotated video, match tables and crops from the saved run are not in the repository. Footage provenance and license terms are recorded but not yet confirmed.

## Team

| Member | Contribution |
| --- | --- |
| Tushar Kumar | Footage, metadata and split; color labels; RGB baseline and Cosmos Reason 2 classification; data and color sections |
| Obinna Edeh | YOLO11n detection, ByteTrack tracking, first-crossing counter, run exports and regression tests (PR #8); detection section |
| Juan Norena | Repository setup; independent manual tally; event matching, evaluation tables and charts; merged notebook (PR #9); evaluation section |

Keep videos, model weights and generated outputs out of version control.

## Change log

- 2026-12-03: Corrected the spelling of Tushar Kumar in the README and notebooks. Rewrote the README for final submission: results, repository layout, setup, video source, reproduction steps and team contributions. Updated the merged notebook status to the evaluated run and embedded the reformatted tracker. Reformatted `crossings.py` and `test_crossings.py` to PEP 8 with no behavior change (five tests pass). Added `requirements.txt`. Removed the committed `yolo11n.pt`; Ultralytics downloads the weights on first use.

- 2026-12-01: Added the detection, tracking and counting report section with source-linked preliminary results, the manual interval boundary and remaining validation limits. Updated the notebook entry point to the combined workflow.

- 2026-11-27: Implemented first-crossing detection with YOLO and ByteTrack, annotated video and CSV exports, per-track crops, independent run folders, notebook integration and five regression tests. Documented Databricks setup and the pending team-footage validation.

- 2026-11-15: Documented project scope, team responsibilities and evaluation plans, and added ignore rules for local data and outputs.
- 2026-11-15: Mapped the Module 4 status form to team deliverables, owners and review criteria.
- 2026-11-15: Clarified overall car counts and category breakdowns in the project scope and evaluation.
- 2026-11-15: Redistributed notebook sections, model experiments and reporting across the three team members.
- 2026-11-15: Matched the deliverable, owner and task table to the Word status form.
- 2026-11-15: Added the drat starter notebook with team roles, code skeletons and analysis prompts.
- 2026-11-15: Added shared Colab setup for GPU checks, Drive video input, Hugging Face login, YOLO and Cosmos Reason 2 with one-frame checks.
- 2026-11-15: Renamed the starter notebook to traffic-detection draft.ipynb and updated its link.

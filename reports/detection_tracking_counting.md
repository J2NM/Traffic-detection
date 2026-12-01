# Vehicle detection, tracking and counting

Obinna Edeh | AAI-521 Team 2

## Method

The detection and counting section converts traffic-video frames into individual crossing events for color classification and evaluation. YOLO11n detects objects in the car class, and ByteTrack associates detections across consecutive frames. Each event retains a track ID, a timestamp and references to recent car crops. These records connect the detection section to Tushar's color classification and Juan's manual-tally evaluation.

The saved run used a 1920 by 1080 video containing 4,509 frames at approximately 29.97 frames per second, with a duration of 150.4503 seconds. The counting line extended from pixel (0, 500) to (900, 500). The notebook preview shows that this segment covers the left carriageway. Reported counts therefore describe cars crossing that segment. The scene also contains traffic on the right carriageway outside the line.

The counter uses the bottom-center of each detected bounding box as the vehicle position. A crossing occurs when successive stable positions fall on opposite sides of the line and their connecting segment intersects the finite counting line. A three-pixel margin around the line reduces sensitivity to small position changes. Stable observations more than 30 frames apart do not establish a crossing. The counter records only the first crossing for each track ID, in either direction, and estimates its timestamp by interpolating between the stable positions. The detector confidence threshold was 0.25.

Tracking processes the full video. The combined notebook then selects events in the evaluation interval, starting at 105.3052 seconds and ending before 150.4503 seconds. Timestamps remain relative to the original video. The configuration declares the parameters frozen, although the saved notebook alone cannot establish when that decision occurred relative to inspection of evaluation outputs.

## Outputs and integration

Each completed run produces an annotated video, a crossing CSV, up to three recent crops per counted track and a summary of the counting settings. The CSV fields are `track_id`, `time_seconds` and `crop_paths`. Crop paths resolve relative to the run folder, and track IDs are meaningful within that run. The combined notebook also saves selected crossings, color predictions, evaluation tables and run metadata.

The annotated video allows reviewers to inspect detections, track IDs and the counting line. The crops support color classification. The event timestamps allow Juan to compare automated crossings with independently recorded manual events. A summary file is written after processing completes, and the combined notebook checks the processed frame count against the source metadata before evaluation.

## Saved results

| Measure | Saved notebook result |
| --- | ---: |
| Automated count over the full video | 138 |
| Automated count in the evaluation interval | 43 |
| Manual count in the evaluation interval | 45 |
| Signed count difference | -2 cars |
| Absolute count difference | 2 cars |
| Relative count error | 4.44% |

The manual CSV contains 46 events. Its first event occurs at 105.10 seconds, before the evaluation interval begins, leaving 45 eligible events. The absolute count error is calculated as the absolute difference between 43 and 45, divided by 45 for the relative error.

With a three-second matching tolerance, the saved evaluation pairs all 43 automated events with manual events and leaves two manual events unmatched. It reports precision of 100%, recall of 95.56% and F1 of 97.73%. The same evaluation flags ambiguous timestamp matches. These event-level metrics remain provisional until the candidate pairs are checked against the annotated video. Matching every automated event by time alone does not establish that every matched pair represents the same car.

## Validation and limitations

Five regression tests pass for the supplied tracking module. They cover first crossings, reverse motion, repeat-count prevention, finite-line geometry, the line margin, tracking gaps and invalid endpoints. The export test uses a synthetic video and controlled detections to check crop files, CSV serialization, video readability, independent reruns, empty detections and failed crop writes. These tests establish the behavior of the counting and export code. Traffic-video accuracy is assessed separately through the manual tally.

The saved notebook embeds the same tracking implementation as `crossings.py`. Its recorded execution supports integration of detection, classification and evaluation. The evidence available for this review consists of notebook code, saved outputs, the preview and the manual tally. The annotated video and detailed event tables were unavailable, so individual missed vehicles and their causes have not been verified.

ID changes can cause missed or repeated counts. Bounding-box movement near the line can affect timestamps. The method assumes constant frame rate, and the evaluation uses a temporal segment from the same camera view. Its results therefore provide evidence for this clip and counting line. Broader performance requires additional footage and independent evaluation.

## Sources

- [Combined notebook at the reviewed commit](https://github.com/J2NM/Traffic-detection/blob/fdf7164/Traffic_Detection_Merged.ipynb), configuration and preparation cells, tracking output, and evaluation output.
- [Manual tally at the reviewed commit](https://github.com/J2NM/Traffic-detection/blob/fdf7164/manual_tally_105_150.csv).
- [Tracking implementation](https://github.com/J2NM/Traffic-detection/blob/fdf7164/crossings.py) and [regression tests](https://github.com/J2NM/Traffic-detection/blob/fdf7164/test_crossings.py).

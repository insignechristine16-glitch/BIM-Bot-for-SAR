# BIM-Bot Task 3 Demo Footage Test Set

Second-pass visual review completed November 27, 2026. The reviewed file list and SHA-256 values are fixed in the test manifest.

## Source and authorization

The team confirmed that it has permission to use its BIM-Bot demonstration recordings for this evaluation and that neither model used this footage for training or validation. The manifest connects each extracted frame to its original recording, camera, zero-based decoded frame index, timestamp, crop and SHA-256 hashes. The two November 27 screen recordings share one indoor demonstration session group. The older Main recordings are identified separately by recording context. Camera labels on the screen footage were taken from the active dashboard camera view. Both models receive this exact image list. The team confirmed independence from training and validation. The source records do not independently establish any prior use in model selection.

## Contents and labeling

| Camera | Images with a visible person | Images without a visible person | Total |
| --- | ---: | ---: | ---: |
| Main | 45 | 35 | 80 |
| Night Vision | 15 | 25 | 40 |
| Total | 60 | 60 | 120 |

Each PNG is 320 × 240 pixels. Direct camera exports use the full image. Each screen-derived image uses only the camera viewport, cropped before resizing. The preparation screened for drawn detection boxes and text, visually reviewed the selected frames, and removed exact duplicates and many visually similar frames. A few temporally separated views retain intentionally different positions or viewing angles within one scene group.

The labels use class 0 for person and the YOLO detection format with normalized center coordinates, width and height. Each box encloses the visible extent of a distinct person, clipped to the image. Clearly recognizable cropped body parts such as a leg connected to a visible foot can count. Animals, loose shoes, objects and unclear fragments do not receive person boxes. Ambiguous frames were skipped where possible. An empty label file represents a visually reviewed background image. The two models being compared did not generate these labels.

## Interpretation

Most frames, including all Night Vision images, come from one indoor demo session. Small screen-recording artifacts such as a cursor or compression may remain. The recordings contain intervals with live detection overlays, and frames with visible detection drawings were excluded. This selection can favor frames where the live system drew no boxes. The test can compare performance on this curated subset of BIM-Bot demo footage. The resulting scores should be described within that scope and verified with raw, overlay-free footage from additional independent sessions for broader conclusions.

All 60 person boxes and all 60 no-person labels were reviewed visually again. Six boxes were refined. One Night Vision background frame adjacent to a similar frame was replaced with a different scene view from the demonstration. The review sheets and change log record the reviewed set. The comparison models were not run during review.

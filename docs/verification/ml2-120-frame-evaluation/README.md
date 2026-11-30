# BIM-Bot 120-frame detection evaluation

This folder contains the reviewed held-out BIM-Bot demonstration frames and the
November 27, 2026 evaluation of the deployed YOLOv12s person detector.

## View the frames and labels

- [Images](test-set/images) contains 120 PNGs at 320 × 240 pixels. Open the folder
  in Windows File Explorer or browse the images in GitHub.
- [Labels](test-set/labels) contains matching YOLO text files. The filename stem
  identifies the corresponding image. Class 0 is person. An empty label file
  marks a reviewed frame without a person.
- The [manifest](test-set/test_manifest.csv) lists the camera, frame index,
  annotation status and SHA-256 hashes. The [test-set provenance](test-set/test_provenance.md)
  describes how the frames were selected and reviewed. The contact sheets and
  annotation revision log are in the original ML2 Common Test Ready bundle.

| Camera | Person frames | Background frames | Total |
| --- | ---: | ---: | ---: |
| Main | 45 | 35 | 80 |
| Night Vision | 15 | 25 | 40 |
| Total | 60 | 60 | 120 |

## Read the evaluation

- [Overall metrics](results/comparison.csv) and [camera breakdown](results/by_camera.csv)
  summarize the run. The deployed baseline matched 25 of 60 people and returned
  12 unmatched detections at confidence 0.25 and matching IoU 0.50.
- [Per-image counts](results/per_image_counts.csv),
  [predictions](results/deployed_baseline_predictions.json) and
  [ground truth](results/ground_truth.json) record the detailed results.
- The [precision–recall plot](results/precision_recall_iou50.png) and
  [run configuration](results/run_config.json) document the scoring and settings.

These scores describe the deployed baseline on the curated demo footage. The
fine-tuned model comparison on the same frames is pending.

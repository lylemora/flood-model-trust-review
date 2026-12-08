# Data

`per_class_results.csv` has one row per FloodNet class.

- `approx_pixel_share_pct`: approximate share of all pixels in the dataset. These values were read from a chart in the original project, except Building-flooded (1.84%), which was reported exactly. They are close but not exact. [Replace with exact values from the project notebook if available.]
- `resnet34_test_iou`: per-class IoU on the 448-image test set for the U-Net with a ResNet-34 encoder.

Full dataset: FloodNet Supervised v1.0 (Rahnemoonfar et al., 2021), Hurricane Harvey drone images, license CDLA-Permissive 1.0. It is about 13 GB, so it is not stored in this repo. You do not need it for this case study.

[Add a small sample of images and masks to a `sample_images/` folder here.]

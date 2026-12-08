# Data

`per_class_results.csv` has one row per FloodNet class.

- `pixel_share_pct`: share of all pixels in the full dataset (2,343 images), from the project's data exploration notebook.
- `resnet34_test_iou`: per-class IoU on the 448-image test set for the U-Net with a ResNet-34 encoder.

Full dataset: FloodNet Supervised v1.0 (Rahnemoonfar et al., 2021), Hurricane Harvey drone images, license CDLA-Permissive 1.0. It is about 13 GB, so it is not stored in this repo. You do not need it for this case study. If you want to explore the full data, see `Scripts/optional/`.

[Add a small sample of images and masks to a `sample_images/` folder here, or delete this line.]

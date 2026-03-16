# Sentinel-2 Amazon Mining Dataset

This repository contains the dataset and metadata to support the double-blind review process. The dataset provides Sentinel-2 image patches from the Brazilian Legal Amazon sampled across different mining proportion ranges.

## Folder Structure

All images are provided in PNG format and are organized into folders based on their mining proportion interval.

* `0/`: 1300 images with 0% mining
* `0_10/`: 130 images with 0% to 10% mining
* `10_20/`: 130 images with 10% to 20% mining
* `20_30/`: 130 images with 20% to 30% mining
* `30_40/`: 130 images with 30% to 40% mining
* `40_50/`: 130 images with 40% to 50% mining
* `50_60/`: 130 images with 50% to 60% mining
* `60_70/`: 130 images with 60% to 70% mining
* `70_80/`: 130 images with 70% to 80% mining
* `80_90/`: 130 images with 80% to 90% mining
* `90_100/`: 130 images with 90% to 100% mining

## Metadata

The `manifest.csv` file contains the detailed information for each image patch. The columns include the image identifier, the assigned mining proportion range, the geographic bounding box coordinates, and a suggested split for training and testing.

## Usage and Preprocessing

Due to the way Google Earth Engine exports spatial grids, the actual image dimensions vary slightly around the 128x128 pixel target size. We strongly recommend applying a standard center crop or resizing operation to unify the input shapes before feeding the patches into any machine learning model.
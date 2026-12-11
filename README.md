# RiseTrack

**Reliability-guided 3D multi-object tracking using LiDAR in maritime environments**

> The full source code and pretrained models will be released upon acceptance.

<p align="center">
  <img src="assets/Framework.jpg" width="95%">
</p>

## Overview

RiseTrack is a hybrid reliability-guided framework for LiDAR-based 3D multi-object tracking in maritime environments.

RiseTrack runs on LiDAR point clouds only and does not require external ego-pose inputs.

## Main Results

Results on the [MarScenes3D](https://doi.org/10.1038/s41597-026-08704-z) validation split:

| Method | HOTA | DetA | AssA | MOTA | IDF1 | IDSW |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| SimpleTrack | 41.259 | 35.498 | 49.374 | 16.544 | 50.583 | 618 |
| **RiseTrack (ours)** | **43.660** | **36.165** | **53.743** | **30.037** | **56.772** | **221** |

Cross-domain evaluation on KITTI (Car, LiDAR-only CenterPoint detections): **66.127 MOTA** and **63.251 HOTA** without external ego-poses.

## Dataset

RiseTrack is evaluated on **MarScenes3D**, a multimodal dataset collected in real-world maritime navigation scenarios.

- Paper: https://doi.org/10.1038/s41597-026-08704-z
- Data: https://doi.org/10.57760/sciencedb.35872
- Toolkit: https://github.com/wyt1004/MarScenes3D

## Release Plan

- [x] Project page and framework overview
- [ ] Inference code and pretrained models
- [ ] Training code and configuration files
- [ ] Evaluation scripts for MarScenes3D and KITTI
- [ ] Visualization tools

## Citation

The citation will be provided after publication.


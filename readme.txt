# Code and Test Data for Two-View Trajectory Analysis
## (Top View: Equal-Area Concentric Zones; Side View: Y-Based Three-Layer Division)

## 1. Overview and Purpose

This repository contains the complete code, DeepLabCut (DLC) outputs, and test
videos used for trajectory preprocessing and spatial zoning in two camera views:

1. **Top view (horizontal/planar view)**:
   After removing points outside the outer reference rectangle, the inner
   reference rectangle is divided into three equal-area zones using projective
   (homography) coordinates, and the region between the outer and inner
   rectangles forms an additional outer zone (4 zones in total).
2. **Side view**:
   After removing points outside the outer reference rectangle, all remaining
   points (including those between the outer and inner rectangles) are divided
   into three horizontal layers (Top / Middle / Bottom 1/3) based on the
   Y-coordinate difference of the inner reference rectangle.

Because the reference geometry is defined on the first frame of each video,
test videos are provided so that reviewers can reproduce the 8-point manual
annotation. The videos are read **only once** to obtain the first frame; after
the 8 points are clicked, the video is closed and is never used again. All
downstream processing is performed purely on the DLC-derived Excel/CSV tables.

---

## 2. Repository Structure

Suggested archive layout:

```text
Trajectory_Analysis/
├── README.md
├── DeepLabCut/
│   ├── TopView_DLC/
│   │   ├── config.yaml / pose_cfg.yaml (DLC project configs, optional)
│   │   └── exported_tracking.xlsx (or .csv)
│   └── SideView_DLC/
│       ├── config.yaml / pose_cfg.yaml (optional)
│       └── exported_tracking.xlsx (or .csv)
├── Videos/
│   ├── top_view_test.mp4
│   └── side_view_test.mp4
├── MATLAB/
│   ├── zebra_topview.m
│   ├── zebra_sideview.m
│   └── test_data/
│       ├── top_view_test.xlsx
│       └── side_view_test.xlsx
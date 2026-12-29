# VOOM (ICRA 2024)
RGB-D object SLAM in C++ on top of OA-SLAM/ORB-SLAM2. Input: an RGB-D sequence plus YOLOv8 detections as JSON (shipped in `Data/`).

- Build: `build.sh` (DBoW2, g2o, Osmap protobuf, main library); needs Pangolin, OpenCV 3, Eigen, dlib, protobuf.
- Run: `bin/rgbd_tum_with_ellipse` (TUM) or `bin/rgbd_diamond_with_ellipse` (LM-Data); arguments in `script`.
- `src/Tracking.cc` tracking and object association, `src/ObjectMatcher.cc` Wasserstein matching, `src/LocalMapping.cc`,
  `src/OptimizerObject.cc`, `src/System.cc` (the loop-closing thread is commented out, line 90).
- Only that thread fills the keyframe database, so relocalisation never finds a candidate: a tracking loss is final.
- Outputs: live pose of every frame (identity when lost), keyframes, objects, map.

## Docker (replication files)
`Dockerfile` builds VOOM and the ORB-SLAM2 baseline without viewer; `docker/patch_*.sh` hold all build-time changes.
`docker/fetch_data.sh <data>`, `docker/run_one.sh` (one run and its ATE), `docker/run_all.sh <data> <out>`,
`docker/summary.py <out> [slow]`; `docker/criterion.txt` is the pass criterion; `docker/results/` has the tables.
Methods: `voom`, `orb`, `orb_nolc`, and `voom_slow`, `orb_nolc_slow` (at least 0.15 s per frame).

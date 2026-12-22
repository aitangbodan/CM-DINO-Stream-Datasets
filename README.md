# CM-DINO-Stream Datasets

Datasets released with the manuscript **"CM-DINO-Stream: Output-Space Cross-Modal Consistency and a Decoupled Physical Prior for Unsupervised Domain Adaptation in River Surface Velocimetry"**.

Both datasets are derived from the public river video *HighWater* (1920×1080, 50 fps). They are provided for **non-commercial research use** under the conditions stated in the Data Availability Statement of the manuscript. All displacement fields are optical-flow reference fields; neither dataset is an in-situ velocity measurement or an absolute-accuracy benchmark.

| Dataset | Release assets | Size (unzipped) | Reference field | Units |
|---|---|---|---|---|
| CM-DINO-Stream Synthetic PIV Dataset v1.0 | `CM-DINO-Stream_Synthetic-PIV_v1.0.zip` | ~795 MB (7,999 `.npz` + `index.json`) | Farnebäck bidirectional dense optical flow, FB error ≤ 1 px | px / frame pair (Δt = 0.1 s) |
| HighWater Auxiliary Evaluation Set v1.0 | `aux_dataset_highwater_v1.0_part1of2.zip`, `aux_dataset_highwater_v1.0_part2of2.zip` | ~2.16 GB (188 frames + 188 flow files) | Farnebäck bidirectional dense optical flow, FB error ≤ 1 px | px / frame pair (Δt = 0.1 s) |

Unzip `part1of2` and `part2of2` into the **same** parent folder; they merge into one `aux_dataset_highwater/` directory.

---

## 1. CM-DINO-Stream Synthetic PIV Dataset v1.0

Used in Section 5.4 (Table 6) for the synthetic PIV generalization experiment.

- **Samples**: 7,999 paired 128×128 crops (target 8,000; one sample skipped because 24 consecutive random crops failed the valid-pixel criterion). `sample_05649.npz` is intentionally absent; use `data/index.json` as the authoritative sample list.
- **Source**: 188 frame pairs from *HighWater.mp4* (stride 5 frames, 10 fps effective, Δt = 0.1 s).
- **Fields per `.npz`**: `vis1, vis2, nir1, nir2` (uint8, 128×128), `gt` (float16, 128×128×2, dx/dy in px per frame pair), `valid` (bool; true where FB error ≤ 1 px; `gt` is **not** zeroed in invalid pixels), `meta` = `[frame_idx, x, y, pair_idx]`.
- **Split (by source frame pair, 6:2:2)**: train / val / test = 4,807 / 1,554 / 1,638 crops = 112 / 37 / 39 source pairs.
- **Generation**: `make_synthetic_piv_dataset.py --aux ../aux_dataset_highwater --n 8000 --seed 20260930 --out ./data` (requires Python 3.10+, numpy, scipy).
- **Near-infrared modality** is simulated (lower detection rate, lower contrast, larger particle blur, higher noise); it is not measured long-wave infrared imagery.
- **Statistics**: the 7,999 crops come from 188 source pairs (42–43 crops each) and are strongly correlated; the effective independent unit is the source frame pair (`pair_idx`), not the individual `.npz`.

## 2. HighWater Auxiliary Evaluation Set v1.0

Auxiliary set used for the qualitative weight analyses (Figures 6 and 7) and as the displacement source for the synthetic PIV reference field. It is not used for training or for the quantitative tables.

- **Frame pairs**: 188 (stride 5 frames, 10 fps effective, Δt = 0.1 s), each stored as the first-frame JPEG `frames/NNNNNN.jpg` and a flow file `flow_gt/NNNNNN.npz`.
- **Temporal split (6:2:2, no adjacent-frame leakage)**: train / val / test = 112 / 37 / 39 source pairs.
- **Tiling**: 320×320 blocks, 16 px overlap, 28 blocks per frame, **5,264 blocks** total (train 3,136 / val 1,036 / test 1,092).
- **`flow_gt/*.npz`**: `flow` (float16, 1080×1920×2, px per frame pair), `fb_err` (float16, 1080×1920, forward–backward consistency error in px), `dt` (0.1 s).
- **`weight_example.npz`**: one worked example of the pixel-wise confidence terms `c_tex`, `c_fb`, `w` (1080×1920) and `frame_idx`.
- **`index.json`**: per-pair `frame_idx`, `next_idx`, `dt_s`, `split`, `fb_valid_ratio`, and per-block `x`, `y`, `fb_valid_px`, `mean_speed_px`.
- **Screening**: pixels with FB error ≤ 1 px are treated as valid; no GSD calibration is applied.

## 3. How to use in the paper's protocol

- Auxiliary qualitative analysis (Figures 6, 7): use `aux_dataset_highwater` blocks as listed in `index.json` (test split = 1,092 blocks).
- Synthetic PIV evaluation (Table 6): use `synthetic_piv_dataset/data/index.json` entries with `split == "test"` (1,638 samples, 39 source pairs); metric = pixel MAE within the `valid` mask.
- Neither dataset supports absolute accuracy claims; errors are reported in pixels per frame pair.

## 4. Related resources

- Code repository: <https://github.com/aitangbodan/CM-DINO-Stream>
- Full citation information is given in the manuscript's Data Availability Statement (reference [40] for the synthetic PIV dataset).

## 5. Versioning

- `datasets-v1.0` (this release): Synthetic PIV v1.0 (7,999 samples) + Auxiliary Evaluation Set v1.0 (188 pairs / 5,264 blocks).
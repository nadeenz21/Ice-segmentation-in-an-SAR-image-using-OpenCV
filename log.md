# Project Log and Results Analysis

Sea ice segmentation from SAR with OpenCV. Scene: Greenland Central East, 22 March 2018.

This file has two parts:

1. **Results analysis** (section 1): the numbers compared properly, channel against channel first, then with and without
   morphological cleaning, with the reasons. The README only shows the final results; the evidence is here.
2. **Work log** (section 2): what was done on each date, and the open issues.

Terms (SAR, HH / HV, polygon, CT, IoU, F1, morphology) are explained in `README.md`. Numbers in brackets like [1] are the README references.

---

# 1. Results analysis

## 1.1 What was compared

- **Scene:** one file, Central East, 22 March 2018. Every number below comes from this same file.
- **Reference:** expert ice chart, ice = 1 (CT 10 to 92), water = 0 (CT 0 to 2).
- **Scores:** IoU (the strict one) and F1. Only valid pixels are scored.
- **Fixed in every run:** downsampling 4, percentile clip 2 to 98, median blur 5x5, Otsu threshold, choice of "ice = bright or dark" by the better IoU.
- **Comparison 1 (channels):** HH, HV and HH-HV, everything else equal.
- **Comparison 2 (morphology):** with or without opening + closing (5x5 ellipse), everything else equal.

## 1.2 All numbers

| Channel | Ice is | IoU without cleaning | IoU with cleaning | F1 without | F1 with |
|---|---|---|---|---|---|
| HH | bright | 0.3699 | 0.3702 | 0.5401 | 0.5404 |
| **HV** | bright | 0.7769 | **0.7884** | 0.8744 | **0.8817** |
| HH-HV | dark | 0.4111 | 0.4155 | 0.5826 | 0.5871 |

Check: `F1 = 2*IoU / (1 + IoU)` holds for every row, up to rounding in the 4th decimal.

## 1.3 Comparison 1: which channel is better?

### Numbers

| Pair (with cleaning) | IoU difference | Ratio | F1 difference |
|---|---|---|---|
| HV minus HH | +0.4182 | HV is 2.13 times HH | +0.3413 |
| HV minus HH-HV | +0.3729 | HV is 1.90 times HH-HV | +0.2946 |
| HH-HV minus HH | +0.0453 | 1.12 times | +0.0467 |

Without cleaning the picture is the same: HV minus HH = +0.4070, HV minus HH-HV = +0.3658, HH-HV minus HH = +0.0412.

**Ranking (same in both settings, same in IoU and F1): HV >> HH-HV > HH.**

| Channel | IoU (with cleaning) | Verdict |
|---|---|---|
| HV | 0.7884 | **Good.** About 79% of the combined area is shared with the experts. |
| HH-HV | 0.4155 | **Poor.** Slightly better than HH, but far behind HV. |
| HH | 0.3702 | **Poor.** The weakest channel. |

The gap between HV and the others (0.37 to 0.42 IoU) is about 36 times larger than the largest effect of cleaning (0.0115, section 1.4).
The channel is therefore the most important choice in this project.

### Why HV is better (evidence and explanation)

The pictures below are the runs with cleaning (white = ice).

**1. What we see (observation from the figures).**

![HV with cleaning](images/10_result_HV_with_cleaning.png)

*Picture file: `images/10_result_HV_with_cleaning.png`. HV: the predicted ice (middle) follows the curved ice edge of the expert ice (right).*

![HH with cleaning](images/09_result_HH_with_cleaning.png)

*Picture file: `images/09_result_HH_with_cleaning.png`. HH: the ice on the right is found, but a large white area also appears on the left, where the experts say water.*

![HH-HV with cleaning](images/11_result_HH-HV_with_cleaning.png)

*Picture file: `images/11_result_HH-HV_with_cleaning.png`. HH-HV (ice = dark): the predicted ice covers a much larger part of the image than the expert ice.*

- **HV:** the errors are small: a thin speckled strip at the left image edge (false positive), and some expert ice that is dark in the image (false negative).
- **HH and HH-HV:** the dominant error is a very large region of open water marked as ice (false positives).
- Note: precision, recall and the TP / FP / FN counts were not saved, so this error description comes from the pictures and not from measured counts (see TODO).

**2. Why the algorithm behaves like this (the mechanism).** Otsu picks one threshold for the whole image. It works when the grey levels of water
and ice form two separate groups. In HV, open water stays dark, so the groups are separate. In HH, the water brightness changes across the image
(bright on the left, darker on the right), so bright water on the left has the same grey level as ice and cannot be separated by one threshold.
The synthetic picture below reproduces exactly this: row 1 is the HV-like case, row 2 is the HH-like case.

![Otsu easy and hard case](images/17_opencv_otsu_threshold.png)

*Picture file: `images/17_opencv_otsu_threshold.png`. Synthetic illustration (not your data). Row 1: two clear groups, perfect split. Row 2: a brightness gradient, the threshold marks bright water as ice.*

**3. Why the radar might behave like this (literature, not verified here).** Wind-roughened open water can look like ice in HH but stays darker in HV [2],
and backscatter changes with incidence angle and wind [1]. This fits what we see (a left-to-right gradient in HH over water, a clean contrast in HV).
This project did not measure incidence angle or wind, so this part is a plausible explanation, not a proof.

### HH-HV: why is ice the dark side?

The code tested both directions and kept the higher IoU: for HH-HV, "ice = dark" won. The channel is the difference between the two images, so
this is consistent with ice having relatively more cross-polarized signal than water, but the units of the stored values were not checked here.
Its mask still follows the left-to-right gradient, so it over-predicts ice and gains only +0.0453 IoU over HH.

## 1.4 Comparison 2: is morphological cleaning better?

### Numbers

| Channel | IoU change | Relative change | F1 change | Relative change |
|---|---|---|---|---|
| HH | +0.0003 | +0.08% | +0.0003 | +0.06% |
| HV | **+0.0115** | +1.48% | **+0.0073** | +0.83% |
| HH-HV | +0.0044 | +1.07% | +0.0045 | +0.77% |

- **All three changes are positive** (3 of 3 channels improve), but all are **small**: the largest is +0.0115 IoU.
- **The direction (ice = bright or dark) did not change** with cleaning, and the **ranking did not change**.
- **Verdict: cleaning is slightly better, but it is a minor improvement, not a reason to prefer one channel.**

![IoU and F1 chart](images/15_final_results.png)

*Picture file: `images/15_final_results.png`. Light bar = without cleaning, dark bar = with cleaning.*

### Why the gain is small and why HV gains the most

- **HV (+0.0115).** The HV ice edge is broken into small specks and small holes. Opening removes the specks and closing fills the holes, so the mask
  follows the expert shape slightly better.
- **HH (+0.0003).** Its main error is a huge block of bright water. A 5x5 kernel only changes things smaller than a few pixels, so a large block stays.
- **HH-HV (+0.0044).** A large over-predicted region as well, so only small specks at its border improve.
- **What cleaning does not fix:** the speckled strip on the left edge of the HV mask is still there with cleaning, because it is wider than the kernel.

Compare the same channel without and with cleaning (they look almost identical, which agrees with the small numbers):

![HV without cleaning](images/13_result_HV_no_cleaning.png)

*Picture file: `images/13_result_HV_no_cleaning.png`. HV without cleaning. Compare with `images/10_result_HV_with_cleaning.png` above.*

![HH without cleaning](images/12_result_HH_no_cleaning.png)

*Picture file: `images/12_result_HH_no_cleaning.png`. HH without cleaning. Compare with `images/09_result_HH_with_cleaning.png` above.*

![HH-HV without cleaning](images/14_result_HH-HV_no_cleaning.png)

*Picture file: `images/14_result_HH-HV_no_cleaning.png`. HH-HV without cleaning. Compare with `images/11_result_HH-HV_with_cleaning.png` above.*

## 1.5 Both comparisons together

| Effect | Size (IoU) |
|---|---|
| Choosing HV instead of HH | +0.41 to +0.42 |
| Choosing HV instead of HH-HV | +0.37 |
| Adding morphological cleaning | +0.0003 to +0.0115 |

**Best setting: HV with cleaning (IoU 0.7884, F1 0.8817).** If only one change is allowed, use HV. Cleaning is a cheap extra step with a small gain.
The weakness of HH and HH-HV is not noise but a large-scale brightness problem, which needs a different fix (section 1.7, next steps), not stronger cleaning.

## 1.6 Conclusion

1. **HV is clearly the best channel** (IoU 0.78 to 0.79, F1 0.87 to 0.88). HH-HV (0.41 to 0.42) and HH (0.37) are poor.
2. **The reason is how the water looks in each channel:** dark and uniform in HV (one threshold works), brighter and changing across the image in HH and HH-HV (one threshold fails).
3. **Morphological cleaning gives a small, consistent gain** (+0.0003 to +0.0115 IoU) and does not change which channel is best.
4. The OpenCV pipeline (median blur, Otsu, cleaning) is a transparent baseline that works well when the water-ice contrast is clean, and fails when it is not.

## 1.7 How reliable are these conclusions?

- **One scene only.** The method has no random part (same input gives the same output), so there is no run-to-run noise, but the result may differ on another scene.
  Differences of about 0.0003 (HH, cleaning) are negligible; the +0.0115 for HV is small but consistent in direction.
- **No tuning.** Blur size, kernel size, percentile range and downsampling factor were not varied, so the size of the cleaning effect could change with them.
- **The direction choice uses the expert mask** ("ice = bright or dark" is picked by the higher IoU), so scores are slightly optimistic.
- **The reference is not perfect truth.** The expert polygon is a smooth hand-drawn shape, and any polygon with CT >= 10 counts as ice (even 1/10 ice).
  Low-concentration polygons give little radar contrast, so any method will miss part of them. This lowers all scores, in all channels.
- **Error types not measured.** TP / FP / FN counts were not saved, so "false positive" and "false negative" statements come from pictures.

---

# 2. Work log

## 28/11/2026 - Setup and reading the data

**Goal:** open the data and see what is inside.

- Installed `xarray`, `netcdf4`, `opencv-python-headless` in Colab.
- Opened the `.nc` file with `xr.open_dataset` and printed it.
- Variables needed: `sar_primary` (HH), `sar_secondary` (HV), `polygon_icechart`, `polygon_codes`.
- Downsampled everything with `[::4, ::4]` so it runs faster. Factor 4 is arbitrary.

## 29/11/2026 - Expert masks and first baseline (version 1)

**Goal:** build the reference and a first working pipeline.

- Split every `polygon_codes` row on `;` and found the `CT` column.
- CT 0-2 -> water, CT 10-92 -> ice (other codes such as 99 are not scored).
- Built `mask_ice` and `mask_water` with `np.isin`, and `valid_pixels` (SAR has data and pixel is in an ice or water polygon).
- Pipeline: 2-98 percentile clip + scale to 0-255, median blur 5x5, Otsu threshold, IoU and F1.
- Ice can be brighter or darker than the threshold, so both are tested and the higher IoU is kept.
- Ran HH, HV and HH-HV with plots. **This is version 1 (no morphology).**

## 30/11/2026 - Morphological cleaning (version 2) and first documentation

**Goal:** see whether cleaning the predicted mask changes the score.

- Version 2 = version 1 + `clean()`: opening then closing, 5x5 elliptical kernel, applied to both candidate masks.
- Added a "Method" column to the results table.
- Wrote the first README and this log, with references for SAR, the dataset, SIGRID-3 CT codes and percentile stretching.
- Removed precision and recall; only IoU and F1 are used.
- Checked the references: none claims that 2-98 is optimal for sea ice, so the values are documented as an untuned default.

## Code fixes (done before 02/12/2026)

Six issues found in the code review are no longer present in the uploaded code:

| # | Issue | Status |
|---|---|---|
| 1 | `channel.items()` should be `channels.items()` | fixed |
| 2 | `Smoothed_hv` vs `smoothed_hv` name mismatch | fixed |
| 3 | `score()` did not return the predicted mask | fixed (returns direction, mask, results) |
| 4 | `import pandas as pd` missing in version 2 | fixed |
| 5 | Arabic comments in `score()` | fixed (none left) |
| 6 | IoU / F1 divide by zero on an empty mask | fixed (returns 0) |

## 02/12/2026 - Results review and documentation rewrite

- Recorded the version 2 (with morphology) results.
- README rewritten: flowchart, SAR / polarization / NetCDF / polygon / metrics diagrams, a table of every term.
- Code, PDFs and pictures put into one project folder with descriptive names.
- At this point version 1 had been run on a different scene, so no fair with / without comparison was possible yet. Fixed on 03/12.

## 03/12/2026 - Same-scene test, titles fixed, documentation restructured

- Version 1 (no cleaning) was re-run on the Central East file, the same file as version 2. This gave the fair comparison in section 1.
- Added `code/compare_with_vs_without_morphology.py`: runs both methods on one `.nc` file and prints one table (not yet run on real data by me; the numbers come from the two PDFs).
- **Decision: the Cape Farewell scene was removed from the project** (all its code, PDF, pictures and results). The project covers Central East only.
- The old version 1 PDF is titled "Morphological Cleaning" although version 1 has no cleaning. Fixed in the version 1 code (title, text, output name `results_v1_no_morphology.pdf`); the old PDF stays as produced until re-run.
- README: the OpenCV part (`medianBlur`, `threshold` with Otsu, `getStructuringElement` + `morphologyEx`) explained function by function with pictures; every picture has its file name under it, plus a picture index.
- **Restructured:** the detailed results comparison and explanation moved from the README to section 1 of this log. The README now shows only the final results with one figure.

## Open issues / TODO

- [x] Fix the six code issues (done before 02/12/2026).
- [x] Run both methods on the same scene and record the comparison (03/12/2026).
- [x] Fix the version 1 title and output file name in the code (03/12/2026).
- [ ] Re-run version 1 so the PDF has the correct title.
- [ ] Save TP / FP / FN counts per channel, so the error types can be measured and not only seen in pictures.
- [ ] Repeat the with / without cleaning test on more scenes.
- [ ] Test the effect of the median blur itself (none, 3, 5, 7), kernel sizes 3, 5, 7, percentile ranges (1-99, 5-95), downsampling factors.
- [ ] Reduce the brightness gradient before thresholding (for example subtract a smooth background) and re-test HH.
- [ ] Test a stricter ice definition (CT >= 40).
- [ ] Check the units of the SAR values (for example dB or not) before interpreting HH-HV.

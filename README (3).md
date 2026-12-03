# Sea Ice Segmentation from SAR Images (OpenCV)

Can a few simple OpenCV steps find sea ice in a satellite radar image, and how close is the
result to a map drawn by human ice experts?

This project reads a SAR image, builds an expert "ice / water" reference, finds ice with OpenCV
(blur, Otsu threshold, and optionally morphological cleaning), and scores the result with IoU and F1.

**How to use this README with the pictures:** every picture has a line under it that says
`Picture file: images/...`. That is the file name inside the `images/` folder of the zip, so you can find the same
picture quickly. A list of all pictures is at the end (section 13).

Numbers in square brackets, like [1], point to the References at the end.

---

## 1. Summary

| | |
|---|---|
| **Input** | One NetCDF (`.nc`) file from the AI4Arctic / ASIP sea-ice dataset: Sentinel-1 SAR + expert ice chart [3]. Scene: Greenland Central East, 22 March 2018 |
| **Method (OpenCV)** | percentile contrast stretch -> median blur -> Otsu threshold -> (optional) morphological opening + closing |
| **Reference** | expert ice chart, turned into a mask where **ice = 1** |
| **Score** | IoU and F1 (1 = perfect match with the expert, 0 = no overlap) |
| **Tools** | Python, OpenCV, xarray, NumPy, Matplotlib, Google Colab |

**Main findings** (final results in section 7, full analysis in `log.md`):

1. **HV is the best channel**: IoU 0.78 without cleaning, 0.79 with cleaning (F1 0.87 and 0.88). Open water is dark in HV, so one threshold separates water from ice.
2. **HH and HH-HV are much weaker** (IoU about 0.37 and 0.41 to 0.42). They mark large areas of bright open water as ice.
3. **Morphological cleaning helps only a little.** On the same scene, IoU changes by +0.0003 (HH), +0.0115 (HV) and +0.0044 (HH-HV). The ranking of the channels does not change.
4. **Choosing the channel matters far more than cleaning:** HV vs HH differs by about 0.4 IoU, cleaning changes the score by 0.01 at most.

---

## 2. Project layout

```
sar_project/
|-- README.md                 <- this file
|-- log.md                    <- results analysis (numbers, comparison, reasons) + dated work log
|-- code/
|   |-- v1_baseline_no_morphology_central_east.py     (no cleaning)
|   |-- v2_with_morphology_central_east.py            (with cleaning)
|   `-- compare_with_vs_without_morphology.py         (runs both methods on one scene)
|-- results/
|   |-- results_v1_no_morphology_central_east.pdf
|   `-- results_v2_with_morphology_central_east.pdf
|-- data/
|   `-- Data_ice_water_scene_selection.xlsx           (reference sheet: % ice, % water, % no data for 461 scenes; the chosen scene row is highlighted)
`-- images/                   <- all diagrams and result figures (list in section 13)
```

---

## 3. How the program works (flowchart)

Read it top to bottom. The **green** branch builds the *reference* (what the experts say).
The **blue** branch prepares the *satellite image*. The two meet at `valid_pixels`, then the
threshold result is compared with the expert mask. The **dashed orange** box exists only in version 2.

![Program flowchart](images/01_flowchart.png)

*Picture file: `images/01_flowchart.png`. The whole program on one page.*

---

## 4. Background for readers new to the topic

### 4.1 What is SAR?

**SAR (Synthetic Aperture Radar)** is a radar on a satellite. It sends microwave pulses to the
surface and records how much comes back. That returned signal is called **backscatter**.
Because the radar makes its own signal, it works at night and through clouds, which is why it is
widely used for sea ice in polar regions [1].

![How SAR sees water and ice](images/02_sar_backscatter.png)

*Picture file: `images/02_sar_backscatter.png`. Calm water bounces the pulse away (dark pixel); rough ice scatters a lot back (bright pixel).*

Real images are more complicated, because backscatter also depends on ice type, surface roughness,
polarization, wind over water [1], and the **incidence angle** (the angle at which the pulse hits the surface,
which changes across the image).

### 4.2 What are HH, HV and HH-HV?

**Polarization** describes the orientation of the radar wave. **H** = horizontal, **V** = vertical.
The two letters are *sent* then *received*.

![HH, HV and HH-HV](images/03_polarization.png)

*Picture file: `images/03_polarization.png`. The three channels and how water and ice usually look in each.*

| Channel | Variable in the file | Meaning |
|---|---|---|
| **HH** | `sar_primary` | send H, receive H (co-polarized) |
| **HV** | `sar_secondary` | send H, receive V (cross-polarized) |
| **HH-HV** | computed in the code | difference between the two channels |

Wind-roughened open water can look similar to ice in HH, while it tends to stay darker in HV [2].
That is why the project tests all three channels separately.

### 4.3 What is a NetCDF (`.nc`) file?

**NetCDF** is a scientific file format that stores several named arrays (layers) in one file,
together with descriptions of each. Here one file holds the SAR images **and** the expert ice chart
on the **same pixel grid**, so pixel (row, column) means the same place in every layer.
The Python library **xarray** opens it.

![Layers inside the .nc file](images/04_netcdf_layers.png)

*Picture file: `images/04_netcdf_layers.png`. The four layers we use: HH image, HV image, polygon ID image, polygon table.*

### 4.4 What is the ice chart? (polygon, polygon ID, CT)

Ice analysts draw **polygons** (outlined areas) on a map and describe the ice inside each polygon
with the WMO "egg code" system. In the dataset, these polygons are projected onto the SAR grid so
they can be used as labels [3][4].

- **`polygon_icechart`**: an image. Each pixel stores the **ID number of the polygon** it belongs to
  (NaN outside the chart; the code sets it to 0).
- **`polygon_codes`**: a table. One row per polygon ID, with the codes (CT, CA, SA, FA, ..., POLY_TYPE)
  separated by `;`. The first row is the header.

To know what a pixel is: read its polygon ID, then look that ID up in the table.

**CT** is the *total concentration of ice* in a polygon, in tenths of the area. Code values come from
the WMO SIGRID-3 standard [5]:

| CT code | Meaning |
|---|---|
| 00 | Ice free |
| 01 | Less than 1/10 (open water) |
| 02 | Bergy water |
| 10, 20, ... 90 | 1/10, 2/10, ... 9/10 |
| 91 | More than 9/10, less than 10/10 |
| 92 | 10/10 |
| 99 | Unknown |

**Rule used in this project:** CT 0-2 = **water**, CT 10-92 = **ice**. Other codes (for example 99) are not scored.
This split follows the code table, but "what counts as ice" is a choice of this project: a polygon with only
1/10 ice is still called ice. A stricter rule (for example CT >= 40) would change the scores.

![From polygon IDs to expert masks](images/05_polygon_to_mask.png)

*Picture file: `images/05_polygon_to_mask.png`. Left: polygon IDs. Middle: the table that says water or ice. Right: the resulting expert mask.*

The result is the **expert mask** (also called the **reference mask**): a yes/no image where
**ice = 1 (white)** and water = 0 (black). The predicted mask is judged against it.
The chart is drawn by humans, so it is a strong reference but not perfect pixel-level truth.

### 4.5 How the result is scored (IoU and F1)

![TP, FP, FN, IoU, F1](images/06_metrics_iou_f1.png)

*Picture file: `images/06_metrics_iou_f1.png`. Blue circle = expert ice, orange circle = predicted ice. The overlap is TP.*

- **TP** (true positive): ice found correctly.
- **FP** (false positive): water wrongly marked as ice.
- **FN** (false negative): ice that was missed.
- **IoU** (Intersection over Union) = `TP / (TP + FP + FN)`: overlap divided by combined area.
- **F1** = `2TP / (2TP + FP + FN)`.
- Only **valid pixels** are scored: pixels where the SAR has data and that lie inside an ice or water polygon.

IoU is the stricter score. The two are linked by `F1 = 2*IoU / (1 + IoU)`, so F1 is always higher than IoU.

### 4.6 Other terms used in the code

| Term | Plain meaning | Where |
|---|---|---|
| **Downsampling** `[::4, ::4]` | keep every 4th row and column so the code runs faster (factor 4 is arbitrary) | start of the code |
| **Percentile clipping (2-98)** | ignore the darkest 2% and brightest 2% of pixels, then stretch the rest to 0-255. Standard *contrast stretching* [6][7][8]. The values 2 and 98 are a common default, **not tuned** for sea ice | `convert_to_greyimage` |
| **Median blur 5x5** | replace each pixel by the median of its 5x5 neighbourhood; reduces **speckle** (the grainy noise typical of radar images) | `smoothed_greyimage` |
| **Otsu threshold** | automatically picks the grey level that best splits the pixels into a dark group and a bright group | `score` |
| **ice = bright / ice = dark** | ice can be brighter or darker than the threshold, so both are tested and the higher IoU is kept (note: this choice uses the expert mask) | `score` |
| **Morphological opening** | erode then dilate: removes small white specks | `clean` (v2 only) |
| **Morphological closing** | dilate then erode: fills small black holes | `clean` (v2 only) |
| **Kernel (5x5 ellipse)** | the small shape that slides over the mask during opening and closing | `clean` (v2 only) |

---

## 5. Step by step: what each part of the code does

| Step | Code | What happens | OpenCV? |
|---|---|---|---|
| 1 | `xr.open_dataset(...)` | open the `.nc` file | no (xarray) |
| 2 | `[::4, ::4]` | downsample every layer | no (NumPy) |
| 3 | `polygon_codes_list` | split every table row on `;` | no |
| 4 | `ct_col`, `ice_ids`, `water_ids` | read CT, sort polygon IDs into ice / water | no |
| 5 | `np.isin(...)` | build `mask_ice`, `mask_water` (the expert masks) | no (NumPy) |
| 6 | `valid_pixels`, `crop` | choose which pixels are scored and crop the plots to them | no |
| 7 | `convert_to_greyimage` | clip at 2-98 percentile, scale to 0-255 | no (NumPy) |
| 8 | `smoothed_greyimage` | median blur 5x5 | **yes: `cv2.medianBlur`** |
| 9 | `score` | Otsu threshold, test ice=bright and ice=dark | **yes: `cv2.threshold`** |
| 10 | `clean` (v2 only) | opening then closing on each candidate | **yes: `cv2.getStructuringElement`, `cv2.morphologyEx`** |
| 11 | `evaluate_ice_mask` | TP / FP / FN -> IoU and F1 (returns 0 if a mask is empty) | no |
| 12 | plotting + reportlab | 3 panels per channel and a PDF report | no (Matplotlib) |

Steps 8, 9 and 10 are the OpenCV part. They are explained one by one, with pictures, in section 8.

---

## 6. The two code versions

Both versions run on the **same scene file** (`20180322T080525_S1A_AMSR2_IcechartGreenlandCentralEast.nc`, Central East,
22 March 2018). This makes the with / without cleaning comparison fair.

| Code file | Morphological cleaning | Result PDF |
|---|---|---|
| `v1_baseline_no_morphology_central_east.py` | **No** | `results_v1_no_morphology_central_east.pdf` |
| `v2_with_morphology_central_east.py` | **Yes** (opening + closing, 5x5 ellipse) | `results_v2_with_morphology_central_east.pdf` |

> **Labelling mistake in the old version 1 PDF:** it is titled "Ice Segmentation with Morphological Cleaning",
> but version 1 has **no** cleaning step. The numbers in it are correct for *no cleaning*; only the title is wrong.
> The version 1 code file in this folder is now fixed (title, text and output name say "WITHOUT Morphological Cleaning").
> The old PDF is kept as produced until it is re-generated.

---

## 7. Final results

**Setup:** one scene (Central East, 22 March 2018), reference = expert ice mask (ice = 1), the same code and settings for every bar.
The only differences are the channel (HH, HV, HH-HV) and whether morphological cleaning is used.
Score 1.0 = perfect match with the experts, 0 = no overlap.

| Channel | Ice is | IoU without cleaning | IoU with cleaning | F1 without | F1 with |
|---|---|---|---|---|---|
| HH | bright | 0.3699 | 0.3702 | 0.5401 | 0.5404 |
| **HV** | bright | 0.7769 | **0.7884** | 0.8744 | **0.8817** |
| HH-HV | dark | 0.4111 | 0.4155 | 0.5826 | 0.5871 |

![Final results](images/15_final_results.png)

*Picture file: `images/15_final_results.png`. Left: IoU. Right: F1. Light bar = without cleaning, dark bar = with cleaning.*

**Conclusions**

1. **Best channel: HV** (IoU 0.78 to 0.79). HH (0.37) and HH-HV (0.41 to 0.42) are much weaker.
2. **Morphological cleaning helps only a little:** +0.0003 (HH), +0.0115 (HV), +0.0044 (HH-HV). The ranking does not change.
3. **Best setting: HV with cleaning** (IoU 0.7884, F1 0.8817).
4. The channel matters far more than the cleaning.

**The full comparison is in `log.md`** (section "Results analysis"): the numbers channel against channel, the reasons why HV works and
HH does not, the with / without cleaning comparison, and the real result pictures (smoothed SAR, predicted ice, expert ice) for every case.

---

## 8. The OpenCV part, function by function (the main part)

OpenCV (`cv2`) is a free library of image-processing functions. In this project it does three jobs:
**(A)** reduce noise, **(B)** decide ice or water, **(C)** clean the decision. Everything before (clipping to 0-255)
and after (scoring) is NumPy and plain Python.

| Job | OpenCV function | What it does in one line | Effect on the score |
|---|---|---|---|
| A. Reduce noise | `cv2.medianBlur` | smooths speckle, keeps edges | not measured separately |
| B. Decide ice / water | `cv2.threshold` with `THRESH_OTSU` | splits dark and bright pixels automatically | **this is the detector**: HV 0.78, HH 0.37 |
| C. Clean the mask (v2 only) | `cv2.getStructuringElement` + `cv2.morphologyEx` | removes specks, fills holes | +0.0003 to +0.0115 |

### 8.1 A. `cv2.medianBlur`: reduce speckle noise

```python
return cv2.medianBlur(x, 5)
```

- `x`: the grey image (numbers 0 to 255, type `uint8`).
- `5`: the window size. For every pixel, OpenCV looks at the 5x5 square around it (25 pixels), sorts the 25 values, and keeps the **middle one** (the median).
- **Why median and not average:** one very bright or very dark noisy pixel cannot become the median, so it disappears, but a real edge between water and ice stays sharp. An average would blur the edge.
- **Why we need it:** radar images are grainy (**speckle**). Without smoothing, the threshold step would mark single noisy pixels as ice.

![Median blur explained](images/16_opencv_median_blur.png)

*Picture file: `images/16_opencv_median_blur.png`. Synthetic example. Left: grainy image. Middle: after the 5x5 median. Right: one row of pixels, grey line = before, blue line = after. The jump between dark and bright is kept.*

**Honest note:** the project did not run a version without the blur, so we cannot say how many IoU points it adds. Testing window sizes 3, 5 and 7 is a next step (section 10).

### 8.2 B. `cv2.threshold` with Otsu: the actual ice / water decision

```python
otsu_threshold, binary_image = cv2.threshold(
    smoothed_sar[valid_pixels], 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU)

bright = smoothed_sar > otsu_threshold
dark   = smoothed_sar <= otsu_threshold
```

- `smoothed_sar[valid_pixels]`: only the pixels inside the chart are used to find the threshold, so the black no-data areas do not disturb it.
- `0, 255`: with Otsu the first number (0) is ignored; 255 is the value given to "white" pixels in the returned `binary_image`. The code does not use `binary_image`; it only keeps the **threshold number** and builds its own masks.
- `cv2.THRESH_OTSU`: do not use a threshold chosen by hand; let OpenCV find it.

**How Otsu finds the threshold:** draw a **histogram** (how many pixels have each grey level 0 to 255). If the image has a dark group (water)
and a bright group (ice), the histogram has two humps. Otsu tries every threshold from 0 to 255 and keeps the one that separates the two groups best
(the two groups are as tight and as far apart as possible).

Then the code builds **two candidates**: `bright` (ice = brighter than the threshold) and `dark` (ice = darker). It scores both against the expert
mask and keeps the one with the higher IoU. (This uses the expert mask, so scores are slightly optimistic, see section 9.)

![Otsu threshold explained](images/17_opencv_otsu_threshold.png)

*Picture file: `images/17_opencv_otsu_threshold.png`. Synthetic example, two rows. Red line = the threshold Otsu picked.
Row 1 (easy, like HV): two clear humps, perfect split. Row 2 (hard, like HH): water brightness changes across the image, the humps overlap, and the threshold also marks bright water on the left as ice.*

**This explains the results:**
- HV looks like row 1, so Otsu works: IoU 0.78.
- HH and HH-HV look like row 2: one global threshold cannot separate bright water from ice, so IoU is 0.37 to 0.42.

### 8.3 C. Morphological cleaning (version 2): `cv2.getStructuringElement` + `cv2.morphologyEx`

```python
kernel = cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (5, 5))
m = cv2.morphologyEx(m, cv2.MORPH_OPEN,  kernel)
m = cv2.morphologyEx(m, cv2.MORPH_CLOSE, kernel)
```

- `cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (5, 5))`: makes the **kernel**, a small 5x5 shape (an ellipse, almost a circle) that slides over the mask.
- `MORPH_OPEN` = *erode, then dilate*. Erode shrinks white areas (small white specks vanish), then dilate grows the rest back. **Result: small white specks are removed.**
- `MORPH_CLOSE` = *dilate, then erode*. Dilate grows white areas (small black holes fill up), then erode shrinks back. **Result: small black holes are filled.**
- The code does open first, then close, so noise is removed before gaps are filled.

![Opening and closing explained](images/07_morphology_explained.png)

*Picture file: `images/07_morphology_explained.png`. Synthetic example. Left: noisy mask. Middle: after opening, the outside specks are gone. Right: after closing, the holes inside are filled.*

**Effect in this project:** it only fixes small defects. It gave +0.0115 for HV (speckled ice edge) and almost nothing for HH
(large wrong blocks), as shown in the results analysis in `log.md`.

### 8.4 What OpenCV gives in this project, and its limits

**Benefits**
- **Transparent:** every step (blur, threshold, opening, closing) can be explained and drawn, as in the pictures above.
- **No training data and no GPU:** it runs in free Google Colab, even from a phone.
- **Fast and simple:** one function per step.
- **A clear baseline:** it shows where a simple method works (HV, IoU 0.78 to 0.79) and where it breaks (HH, HH-HV).

**Limits (seen in the results)**
- One **global** threshold cannot handle a brightness gradient (HH, HH-HV).
- Morphology only fixes **small** defects, not large wrong areas.
- No knowledge of ice type, wind or radar angle.

The failures are exactly why the research literature uses more advanced methods such as deep learning [4]. This project is a baseline, not the best possible accuracy.

---

## 9. Limitations

- Only **one scene** (Central East) was tested.
- One **global** Otsu threshold cannot handle brightness gradients, different ice types or wind conditions.
- The choice "ice = bright or dark" uses the expert mask, so scores are slightly optimistic compared with a real unsupervised use.
- Downsampling by 4 loses detail at polygon edges.
- "Ice" is any polygon with CT >= 10 (simple definition).
- Percentiles (2, 98), the factor 4, the blur size and the 5x5 kernel were **not tuned**. No cited source says 2-98 is optimal for sea ice; it is a standard default [6][7][8].
- The expert chart is made by people and is not perfect ground truth.

## 10. Next steps

1. Run the with / without cleaning test on more scenes with `compare_with_vs_without_morphology.py`.
2. Test blur sizes (none, 3, 5, 7), kernel sizes 3, 5, 7, percentile ranges (1-99, 5-95), downsampling factors.
3. Reduce the brightness gradient before thresholding (for example subtract a smooth background) and see how HH changes.
4. Test a stricter ice definition (CT >= 40).

## 11. How to run (Google Colab)

1. Upload a `.nc` file to Colab and fix the path in `xr.open_dataset(...)`.
2. Run the cells in order. Packages: `xarray`, `netcdf4`, `opencv-python-headless`, `numpy`, `matplotlib`, `pandas`, `reportlab`.
   In Colab: `!pip install -q xarray netcdf4 opencv-python-headless reportlab`
3. You get 3 plots per channel (smoothed SAR, predicted ice, expert ice) and a PDF report.
   Version 2 also downloads the PDF automatically (`google.colab.files`, so it works only in Colab).

## 12. Dates

- Writing the code and loading the `.nc` data: 28-29/11/2026
- Documentation: 30/11/2026
- Results review and documentation rewrite: 02/12/2026
- Same-scene test without cleaning added; results analysis moved to `log.md`: 03/12/2026

---

## 13. Picture index (every file in `images/`)

| File | What it shows | Section |
|---|---|---|
| `01_flowchart.png` | program flowchart | 3 |
| `02_sar_backscatter.png` | how SAR sees water and ice | 4.1 |
| `03_polarization.png` | HH, HV, HH-HV | 4.2 |
| `04_netcdf_layers.png` | layers inside the `.nc` file | 4.3 |
| `05_polygon_to_mask.png` | polygon IDs to expert mask | 4.4 |
| `06_metrics_iou_f1.png` | TP, FP, FN, IoU, F1 | 4.5 |
| `07_morphology_explained.png` | opening and closing (synthetic) | 8.3 |
| `09_result_HH_with_cleaning.png` | HH result, with cleaning (real) | log.md |
| `10_result_HV_with_cleaning.png` | HV result, with cleaning (real) | log.md |
| `11_result_HH-HV_with_cleaning.png` | HH-HV result, with cleaning (real) | log.md |
| `12_result_HH_no_cleaning.png` | HH result, no cleaning (real) | log.md |
| `13_result_HV_no_cleaning.png` | HV result, no cleaning (real) | log.md |
| `14_result_HH-HV_no_cleaning.png` | HH-HV result, no cleaning (real) | log.md |
| `15_final_results.png` | final results: IoU and F1, all channels, with / without cleaning | 7 |
| `16_opencv_median_blur.png` | median blur (synthetic) | 8.1 |
| `17_opencv_otsu_threshold.png` | Otsu threshold, easy vs hard case (synthetic) | 8.2 |

"Synthetic" means a small made-up example drawn to explain the idea. "Real" means a picture from your SAR data.

---

## References

[1] Dierking, W. (2013). Sea ice monitoring by synthetic aperture radar.
*Oceanography*, 26(2), 100-111. https://doi.org/10.5670/oceanog.2013.33

[2] Zakhvatkina, N., Korosov, A., Muckenhuber, S., Sandven, S., & Babiker, M. (2017).
Operational algorithm for ice-water classification on dual-polarized RADARSAT-2 images.
*The Cryosphere*, 11, 33-46. https://doi.org/10.5194/tc-11-33-2017

[3] Saldo, R., Brandt Kreiner, M., Buus-Hinkler, J., Pedersen, L. T., Malmgren-Hansen, D.,
Nielsen, A. A., & Skriver, H. (2021). *AI4Arctic / ASIP Sea Ice Dataset - version 2*
[Data set]. Technical University of Denmark. https://doi.org/10.11583/DTU.13011134.v3
(The file name and structure match this dataset. Please confirm against where the file was downloaded.)

[4] Chen, X., Patel, M., Pena Cantu, F. J., Park, J., Noa Turnes, J., Xu, L., Scott, K. A.,
& Clausi, D. A. (2024). MMSeaIce: a collection of techniques for improving sea ice
mapping. *The Cryosphere*, 18, 1621-1632. https://doi.org/10.5194/tc-18-1621-2024

[5] JCOMM Expert Team on Sea Ice (2014). *SIGRID-3: A vector archive format for sea ice
georeferenced information and data, Version 3.0* (WMO/TD-No. 1214, JCOMM Technical
Report No. 23). WMO & IOC, Geneva. See Appendix E, Table 1 (concentration codes).
https://doi.org/10.25607/obp-1498.2

[6] scikit-image documentation. *Histogram Equalization* (contrast stretching example).
https://scikit-image.org/docs/stable/auto_examples/color_exposure/plot_equalize.html

[7] van der Walt, S., Schonberger, J. L., Nunez-Iglesias, J., Boulogne, F., Warner, J. D.,
Yager, N., Gouillart, E., Yu, T., & the scikit-image contributors (2014).
scikit-image: image processing in Python. *PeerJ*, 2, e453.
https://doi.org/10.7717/peerj.453

[8] Fisher, R., Perkins, S., Walker, A., & Wolfart, E. (2003). *Contrast Stretching*,
Hypermedia Image Processing Reference (HIPR2), University of Edinburgh.
http://homepages.inf.ed.ac.uk/rbf/HIPR2/stretch.htm

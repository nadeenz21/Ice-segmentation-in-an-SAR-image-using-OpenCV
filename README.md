# Sea Ice Segmentation from SAR Images (OpenCV)

Can a few simple OpenCV steps find sea ice in a satellite radar image, and how close is the
result to a map drawn by human ice experts?

This project reads a SAR image, builds an expert "ice / water" reference, finds ice with OpenCV
(blur, Otsu threshold, and optionally morphological cleaning), and scores the result with IoU and F1.

Numbers in square brackets, like [1], point to the References at the end.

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
|-- results/
|   |-- results_v1_no_morphology_central_east.pdf
|   `-- results_v2_with_morphology_central_east.pdf
|-- data/
|   `-- Data_ice_water_scene_selection.xlsx           (reference sheet: % ice, % water, % no data for 461 scenes; the chosen scene row is highlighted)
`-- images/                   <- all diagrams and result figures (list in section 13)
```

---

## 3. How the program works (flowchart)

<img width="1004" height="1429" alt="01_flowchart" src="https://github.com/user-attachments/assets/3b867dda-1289-410d-992b-6bbbc8e16bb9" />



## 4. Background 

### 4.1 What is SAR?

**SAR (Synthetic Aperture Radar)** is a radar on a satellite. It sends microwave pulses to the
surface and records how much comes back. That returned signal is called **backscatter**.
Because the radar makes its own signal, it works at night and through clouds, which is why it is
widely used for sea ice in polar regions [1].

<img width="1113" height="770" alt="02_sar_backscatter" src="https://github.com/user-attachments/assets/7c548601-f605-4527-a101-fdeb28016339" />

Real images are more complicated, because backscatter also depends on ice type, surface roughness,
polarization, wind over water [1], and the **incidence angle** (the angle at which the pulse hits the surface,
which changes across the image).

### 4.2 What are HH, HV and HH-HV?

**Polarization** describes the orientation of the radar wave. **H** = horizontal, **V** = vertical.
The two letters are *sent* then *received*.

<img width="1113" height="631" alt="03_polarization" src="https://github.com/user-attachments/assets/f881c235-56cf-4d6b-a307-431caf47ca30" />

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

<img width="1666" height="676" alt="04_netcdf_layers" src="https://github.com/user-attachments/assets/f88cf9d3-4b0f-456a-9eba-14b8902cc91a" />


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

<img width="1666" height="602" alt="05_polygon_to_mask" src="https://github.com/user-attachments/assets/6ee7000b-d74f-4320-84df-f5037f6a5137" />


The result is the **expert mask** (also called the **reference mask**): a yes/no image where
**ice = 1 (white)** and water = 0 (black). The predicted mask is judged against it.

### 4.5 How the result is scored (IoU and F1)

<img width="957" height="610" alt="06_metrics_iou_f1" src="https://github.com/user-attachments/assets/c7f0e70f-830c-4916-938a-bac499aa517a" />

- **TP** (true positive): ice found correctly.
- **FP** (false positive): water wrongly marked as ice.
- **FN** (false negative): ice that was missed.
- **IoU** (Intersection over Union) = `TP / (TP + FP + FN)`: overlap divided by combined area.
- **F1** = `2TP / (2TP + FP + FN)`.
- Only **valid pixels** are scored: pixels where the SAR has data and that lie inside an ice or water polygon.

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

## 5. Final results

**Setup:** one scene (Central East, 22 March 2018), reference = expert ice mask (ice = 1), the same code and settings for every bar.
The only differences are the channel (HH, HV, HH-HV) and whether morphological cleaning is used.
Score 1.0 = perfect match with the experts, 0 = no overlap.

| Channel | Ice is | IoU without cleaning | IoU with cleaning | F1 without | F1 with |
|---|---|---|---|---|---|
| HH | bright | 0.3699 | 0.3702 | 0.5401 | 0.5404 |
| **HV** | bright | 0.7769 | **0.7884** | 0.8744 | **0.8817** |
| HH-HV | dark | 0.4111 | 0.4155 | 0.5826 | 0.5871 |

<img width="1665" height="665" alt="15_final_results" src="https://github.com/user-attachments/assets/5433f37e-1823-4f2a-b3ee-28c2e796ef28" />


**Conclusions**

1. **Best channel: HV** (IoU 0.78 to 0.79). HH (0.37) and HH-HV (0.41 to 0.42) are much weaker.
2. **Morphological cleaning helps only a little:** +0.0003 (HH), +0.0115 (HV), +0.0044 (HH-HV). The ranking does not change.
3. **Best setting: HV with cleaning** (IoU 0.7884, F1 0.8817).
4. The channel matters far more than the cleaning.

**The full comparison is in `log.md`** (section "Results analysis"): the numbers channel against channel, the reasons why HV works and
HH does not, the with / without cleaning comparison, and the real result pictures (smoothed SAR, predicted ice, expert ice) for every case.

---

## 6. Limitations

- Only **one scene** (Central East) was tested.
- One **global** Otsu threshold cannot handle brightness gradients, different ice types or wind conditions.
- Downsampling by 4 loses detail at polygon edges.
- "Ice" is any polygon with CT >= 10 (simple definition).
- Percentiles (2, 98), the factor 4, the blur size and the 5x5 kernel were **not tuned**. No cited source says 2-98 is optimal for sea ice; it is a standard default [6][7][8].

## 7. Next steps

1. Run the with / without cleaning test on more scenes with `compare_with_vs_without_morphology.py`.
2. Test blur sizes (none, 3, 5, 7), kernel sizes 3, 5, 7, percentile ranges (1-99, 5-95), downsampling factors.
3. Test a stricter ice definition (CT >= 40).


## 12. Dates

- Writing the code and loading the `.nc` data: 28-29/11/2026
- Documentation: 30/11/2026
- Results review and documentation rewrite: 02-03/12/2026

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

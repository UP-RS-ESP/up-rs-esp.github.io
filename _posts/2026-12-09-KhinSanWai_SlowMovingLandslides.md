---
title: "Tracking Slow-Moving Landslides around Caracas, Venezuela, before the June 2026 Earthquakes"
author: "Khin San Wai"
author_profile: true
date: 2026-12-09
toc: true
toc_sticky: true
toc_label: "Tracking Slow-Moving Landslides around Caracas, Venezuela, before the June 2026 Earthquakes"
header:
  overlay_image: https://github.com/UP-RS-ESP/up-rs-esp.github.io/raw/master/_posts/KhinSanWai_SlowMovingLandslides_figures/header.jpg
  overlay_filter: 0.3
  caption: "Basemap: Esri World Imagery (Source: Esri, Maxar, Earthstar Geographics, and the GIS User Community) | Hillshade: Copernicus GLO-30 DEM"
read_time: false
tags:
  - block matching
  - tracking slow moving landslides
  - Sentinel-2
---

Using 15 Sentinel-2 image pairs spanning six to eight years, this study tests whether block matching can detect slow-moving landslides in densely vegetated north-central Venezuela.

*This internship was supervised by Prof. Dr. Bodo Bookhagen and Florian Leder.*

<script type="text/javascript" async
  src="https://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-MML-AM_CHTML">
</script>


# Introduction

Slow-moving landslides are primarily defined by the gradual downward movement of earth, rock, or soil by frictional sliding along shear zones [1], and unlike rapid catastrophic landslides, they mostly retain coherent surface features over multiple years or decades [2]. The surface displacement rates of slow-moving landslides range from a few millimeters per year up to several meters per year [1]. Although these landslides creep slowly for years or even centuries, they can occasionally transition into rapid or catastrophic failures through changes in internal conditions, such as pore-water pressure or material strength, or through external triggers, such as heavy precipitation or earthquakes [1, 2].

Even without failing, slow-moving landslides damage roads, infrastructure, and they disrupt land use and livelihoods over decades [2]. Despite these risks, a significant number of human settlements lie in areas prone to slow-moving landslides because of socioeconomic drivers such as urban expansion, population growth, terrain constraints and social displacement [3].

This is why predicting when a slow-moving landslide will collapse (moving from retrospective monitoring to real-time failure forecasting) is vital for public safety, infrastructure preservation and disaster risk management [4]. Early warning systems and failure timing models can give municipal planners the data they need to restrict construction in high-risk zones and to update regional hazard maps before catastrophic failures happen [4].

To locate and map slow-moving landslides at local, regional and global scales, people rely on several remote sensing, computational and ground-based methods, such as spaceborne optical image correlation, radar interferometry (InSAR and PS-InSAR), topographic change detection and DEM differencing, machine learning and morphometric analysis, and in situ ground-based networks [1, 2, 4–7].

In this internship project, block matching, a form of spaceborne optical image correlation, was used to study landslides in Venezuela. On 24 June 2026, the region was hit by a magnitude 7.2 earthquake, which followed a magnitude 7.5 event by 39 seconds [8]. The project has two parts: (1) mapping slow-moving landslides before the earthquake from the surface displacement measured by block matching, and (2) mapping the landslide scars caused by the earthquake with a random forest (RF) classifier. Four research questions are addressed:

1. Can block matching detect slow-moving landslides in the study area before the earthquake?
2. What limits block matching in this region?
3. How does the slow-moving landslide signal change when the NAOF2 orientation filter of [4, 9] is applied before block matching?
4. Did the slow-moving landslides detected before the earthquake fail during the earthquake, and does the RF map of earthquake scars capture them?

# Study Area

The study region lies in north-central Venezuela, around Caracas and the adjacent coast, between 10.25°N and 10.64°N and between 67.17°W and 66.59°W ([Figure 1](#Figure1)). The study boundary was drawn based on the areas that the U.S. Geological Survey (USGS) first identified as potentially affected by landslides and earthquake-related damage [8], and it covers all or part of the Capital District and the states of La Guaira, Miranda, and Aragua. The coastal strip of La Guaira has an arid or semi-arid climate, with annual mean temperatures between 23 °C and 28 °C and around 600 mm of rain per year. The Caracas valley and the interior valleys of eastern Miranda have a temperate tropical mountain-valley climate, with 18–23 °C and 800–900 mm of rain per year. In the mountains, such as the El Ávila crest and the Altos Mirandinos around Los Teques, the temperature drops by about 0.6 °C per 100 m of elevation, and rainfall increases with altitude [10]. The bedrock consists mainly of strongly foliated metamorphic rocks, such as schist and gneiss, and the soils are typically thin silty and clayey sands, about 0.5 to 3 m thick [11].

<figure id="Figure1">
<img src="https://github.com/UP-RS-ESP/up-rs-esp.github.io/raw/master/_posts/KhinSanWai_SlowMovingLandslides_figures/fig01_overview.jpg">
<figcaption><b>Figure 1.</b> Overview of the tracked area (Sentinel-2 tile T19PGM, black box) in north-central Venezuela, with the USGS landslide assessment grid [8], state boundaries, Caracas and the detail area (red box) shown in Figures 5–8. Elevation from the Copernicus GLO-30 DEM [12].</figcaption>
</figure>

# Methodology

The methodology has two main parts: (1) tracking slow-moving landslides with block matching and (2) training a random forest model to map the landslide scars after the June 2026 earthquake. [Figures 2](#Figure2) and [4](#Figure4) show the workflow of each part, and the following sections explain each step in detail.

## Satellite data and products

Sentinel-2 Level-2A (L2A) surface reflectance images [13] were used. In this project, only tile T19PGM was tracked; however, the tracking pipeline can be reused for other tiles. The images were downloaded with the Semi-Automatic Classification Plugin (SCP) [14] and Google Earth Engine (GEE) [15], and the cloud cover over the study area was checked visually. As there were no cloud-free images, the images with the least cloud cover in the study area were chosen. The Copernicus GLO-30 DEM [12] was used to calculate slope and aspect.

## Tracking slow-moving landslides

<figure id="Figure2">
<img src="https://github.com/UP-RS-ESP/up-rs-esp.github.io/raw/master/_posts/KhinSanWai_SlowMovingLandslides_figures/fig02_workflow_tracking.png">
<figcaption><b>Figure 2.</b> Workflow of the slow-moving landslide tracking with block matching (Sentinel-2, tile T19PGM).</figcaption>
</figure>

### Image selection for slow-moving landslide tracking

When selecting image pairs for slow-moving landslide tracking, three criteria had to be met. First, both images must be in the same band (band 4 in this project). Second, the two images must be at least six years apart, because a long time gap makes the total displacement large enough to exceed the matching noise. Third, the sun azimuth difference between the two images must less than 10°, because shadows and shading on slopes depend on the sun direction, and different shadows look like motion to the correlation.

To calculate the sun azimuth angle, the NREL solar position algorithm [17] from the pvlib library [16] was applied to one center point of the area of interest. The sun elevation difference between the images was also calculated, but it was not used to select the images.

Fifteen image pairs met these criteria ([Table 1](#table1)). As [Table 1](#table1) shows, one image can be part of several pairs. This means the pairs are not independent, and one cloudy image affects every pair it belongs to. The sun azimuth difference between the images ranges from 1.2° to 9.3°, and the sun elevation difference ranges from 0.3° to 4.7°.

**Table 1.** The 15 Sentinel-2 image pairs used for tracking, with the time gap, sun azimuth difference (Δaz) and sun elevation difference (Δel) between the two images.

| Pair | Image 1 | Image 2 | Gap (days) | Δaz (°) | Δel (°) |
|-------|--------------|--------------|-------------|-------------|-------------|
| 1        | 2017-12-11  | 2024-01-19  | 2230           | 7.59        | 0.31        |
| 2        | 2017-12-11  | 2025-01-08  | 2585           | 4.72        | 1.11        |
| 3        | 2018-01-25  | 2024-01-29  | 2195           | 1.19        | 0.56        |
| 4        | 2018-01-25  | 2024-02-03  | 2200           | 2.99        | 1.44        |
| 5        | 2018-01-25  | 2024-02-18  | 2215           | 9.26        | 4.69        |
| 6        | 2018-01-25  | 2025-01-08  | 2540           | 4.92        | 1.63        |
| 7        | 2018-01-25  | 2026-02-12  | 2940           | 6.82        | 3.40        |
| 8        | 2018-03-11  | 2024-03-14  | 2195           | 2.35        | 0.88        |
| 9        | 2018-03-11  | 2025-02-27  | 2545           | 7.20        | 2.76        |
| 10       | 2018-03-11  | 2025-03-09  | 2555           | 1.26        | 0.28        |
| 11       | 2018-03-11  | 2026-03-21  | 2932           | 6.94        | 2.51        |
| 12       | 2018-04-05  | 2024-04-08  | 2195           | 3.14        | 0.69        |
| 13       | 2018-04-05  | 2024-04-13  | 2200           | 7.86        | 1.04        |
| 14       | 2019-02-09  | 2025-02-27  | 2210           | 8.38        | 4.65        |
| 15       | 2019-02-09  | 2026-02-12  | 2560           | 1.40        | 0.71        |
{: #table1 }

### Tracking slow-moving landslides with block matching

Two workflows were used to track slow-moving landslides: workflow 1 uses raw Sentinel-2 reflectance without preprocessing, and workflow 2 applies the NAOF2 orientation filter [4, 9] before matching. The aim was to see whether removing brightness differences with NAOF2 gives clearer matches than raw reflectance in a vegetated area, even though the Pearson correlation is already invariant to brightness offset and gain inside each tracking block. This was the only step that differed between the two workflows; all other steps were the same.

Dr. Aljoscha Rheinwalt provided the Numba CUDA block matching code as part of the Big Data Analytics class [18], and the QGIS testing plugin by Florian Leder also helped in the process.

### Choosing the parameters for block matching

The final parameters chosen for this project are an oversampling factor (osp) of 7, a block width of 181 m (127 osp pixels) and a search radius of 10 m (7 osp pixels). A block width of 181 m was chosen to get fewer false matches in a vegetated area like the study area, because a larger block covers more texture. The search radius depends on the maximum detectable landslide velocity and on the computing time. Searching ±7 osp pixels means 1 native pixel (10 m) in each direction, so with the longest time gap of 8 years, the maximum detectable velocity is 10 m / 8 yr = 1.25 m/yr per direction (1.67 m/yr for the shortest pairs of 6 years). Searching ±7 osp pixels already took at least one hour for each image pair in the study area. To save computing time, a search radius larger than 7 osp pixels was therefore not used (see below).

#### Why oversampling factor 7?

To choose a suitable oversampling factor, a small test was run on a forest area that is assumed to be stable. As the test area is stable, the displacement should be zero, so any displacement found there is noise. Different osp values (5, 7 and 10) were tested with the same block and search size on the ground (181 m and 10 m) to find out from which osp on a finer step stops reducing the noise.

The total noise has two parts: the image noise and the rounding error, also called precision or quantization noise. Quantization noise is the rounding error introduced when a continuous value is mapped onto a finite set of discrete levels, here the osp steps q = 1/osp. Because the two parts are independent, their squares add, not the values themselves:

Total noise² = image noise² + rounding error²,

rounding error = q / √12 [22]

σ_total = √((σ_u² + σ_v²) / 2)

After tracking, the forward–backward error (efb) filter was applied (see Block matching (GPU) and Post-filters). Rounding error is the noise jumping around the true match, which can be controlled with the osp step. A false match, however, is a match found at a completely wrong place, which has nothing to do with the osp value, and the efb filter removes it. The aspect filter was not applied, because it removes noise vectors by their direction and makes the noise look smaller than it is.

**Table 2.** Noise on stable forest for oversampling factors (osp) of 5, 7 and 10.

| osp | σ_total | σ_round | σ_image | increase by rounding | run time per pair |
|-----|---------|---------|---------|----------------------|-------------------|
| 5   | 0.217   | 0.058   | 0.209   | +3.8 %               | 0.5 s             |
| 7   | 0.207   | 0.041   | 0.203   | +2.0 %               | 1.8 s             |
| 10  | 0.203   | 0.029   | 0.201   | +1.0 %               | 7.4 s             |
{: #table2 }

Noise in native pixels (1 px = 10 m), efb-filtered, median of three pairs, forest pixels only. Increase caused by rounding = σ_total / σ_image − 1, e.g. osp 7: 0.207 / 0.203 − 1 ≈ 2 %.

As expected, the image noise is almost the same for all three osp values. At osp 7, the rounding error is about five times smaller than the image noise and adds only 2 % to the total noise. Using osp 10 would reduce the noise by only 1 % more, but the run time would increase 4.1 times compared to osp 7. From osp 7 on, a finer step no longer reduces the noise noticeably, because the noise is limited by the image itself. Osp 7 was therefore chosen as the best balance between precision and computing time.

### Edge handling

To avoid losing the edges of the area of interest (AoI), the images were cropped with an extra margin of 20 native pixels (200 m) on all sides. Only 10 native pixels are needed to track the pixels at the edge of the AoI; another 10 pixels were added to avoid oversampling distortion (zoom edge error), because the cubic spline (order 3, mode: grid-constant) mixes pixels near the edge with the zeros outside. The margin pixels only provide data to the blocks of the AoI edge pixels, but they are never matched themselves.

At the western edge of the tile, however, there are no data for margin pixels. Tracking therefore starts at the 10th column, and because of oversampling distortion, the results from the 10th to the 15th column should be treated with caution.

### Near-anisotropic orientation filter (NAOF2)

The idea of applying this orientation filter to slow-moving landslides comes from the TerraTrack preprocessing of Nava et al. [4]; Van Wyk de Vries and Wickert [9] originally used the filter for tracking glaciers. The main idea is to replace brightness with local edge information. Four 3 × 3 second-derivative kernels [−1, 2, −1] in the horizontal (a₀), vertical (a₁), diagonal (a₂) and anti-diagonal (a₃) directions measure how much a pixel stands out from its two neighbors along one direction. Each pair of directions is then converted into an angle:

at1 = arctan2(a₀, a₁) (horizontal against vertical)<br>
at2 = arctan2(a₂, a₃) (diagonal against anti-diagonal)

To avoid the angle-wrapping problem, each angle is then replaced by the sum of its cosine and sine:

NAOF2 = cos(at1) + sin(at1) + cos(at2) + sin(at2)

Finally, because NAOF2 always lies between −2√2 and +2√2, the output is mapped to uint16 for the GPU:

$$N_{\text{uint16}} = 1 + \frac{N + 2\sqrt{2}}{4\sqrt{2}} \cdot 65534 \qquad (1)$$

In TerraTrack, a 1-D kernel was used to detect horizontal edges. However, OpenCV 4.13.0 (cv2.filter2D) reads a 1-D kernel as a column, so it behaves as a vertical kernel, and the horizontal direction was never measured in TerraTrack. In this project, the convolve function from scipy.ndimage was used instead, so that all four directions are actually considered. [Figure 3](#Figure3) shows an image before and after the NAOF2 orientation filter.

<figure id="Figure3">
<img src="https://github.com/UP-RS-ESP/up-rs-esp.github.io/raw/master/_posts/KhinSanWai_SlowMovingLandslides_figures/fig03_naof2.jpg">
<figcaption><b>Figure 3.</b> Sentinel-2 image of 29 January 2024 (band 4) in the detail area (a) before and (b) after the NAOF2 orientation filter.</figcaption>
</figure>

### Block matching (GPU)

The similarity of the blocks from the two images was measured with the Pearson correlation coefficient (Equation 2). To make sure that a matched block is correct, a forward–backward check was applied. In the forward match, a block of image 1 is searched in image 2, which gives the horizontal and vertical offsets with the best correlation score. Then, the block of image 2 at that position is searched back in image 1 (backward match). A consistent match should produce a forward–backward error of zero (Equation 3).

$$
r = \frac{\sum \left( x_{i} - \bar{x} \right)\left( y_{i} - \bar{y} \right)}{\sqrt{\sum \left( x_{i} - \bar{x} \right)^{2} \sum \left( y_{i} - \bar{y} \right)^{2}}} \qquad (2)
$$

where r is the correlation coefficient, xᵢ and yᵢ are the pixel values of the two blocks, and x̄ and ȳ are their mean values.

$$
e^{2} = \left( u_{f} + u_{b} \right)^{2} + \left( v_{f} + v_{b} \right)^{2} \qquad (3)
$$

$$u_{f}$$, $$v_{f}$$ = horizontal and vertical offsets from the forward match

$$u_{b}$$, $$v_{b}$$ = horizontal and vertical offsets from the backward match

A pixel becomes invalid when the variance of a block is zero or when the number of common valid pixels is less than 50% of the block size. In the end, block matching gives u (horizontal offset), v (vertical offset), cmax (peak correlation), cmean and cstd (mean and spread of the correlation over the search window, with negative correlations counted as 0 in these statistics), sstd and tstd (standard deviations of the two matched blocks, source and target) and efb2 (squared forward–backward error).

As u and v are in oversampled pixels, they were first converted to native pixels and then to velocity (m/yr) as follows:

$$
u_{\text{px}} = \frac{k}{\text{osp}}, \qquad u_{\text{m/yr}} = \frac{u_{\text{px}} \cdot \text{pixel}}{\Delta t} \qquad (4)
$$

$$u_{\text{px}}$$ = offset in native Sentinel-2 pixels

k = integer offset of u or v in oversampled pixels

osp = oversampling factor

pixel = 10 m (spatial resolution of Sentinel-2 images)

∆t = date of image 2 − date of image 1 (in years)

### Co-registration offset

An image pair can have a small systematic misalignment between the two acquisition dates. Without such a misalignment, the median velocity across the image should be close to zero. If it is not zero, the whole image is shifted. To correct this, one median value of u and one of v over all region pixels of the tile were subtracted from every pixel:

$$
u' = u - \text{median}(u), \qquad v' = v - \text{median}(v) \qquad (5)
$$

### Magnitude and angle

From the corrected u and v values, the magnitude (how far the ground moved) and the angle (in which direction it moved) were calculated:

$$
\lvert d \rvert = \sqrt{u^{2} + v^{2}}, \qquad \theta = \left( \text{arctan2}(u, -v) \cdot \frac{180^{\circ}}{\pi} + 360^{\circ} \right) \bmod 360^{\circ} \qquad (6)
$$

- θ: 0° = north, measured clockwise
- If u = v = 0, θ is set to NaN, because arctan2(0, −0) would give 180° (south), which is a false direction.

### Post-filters

Three filter sets were applied to the outputs of workflow 1 (without the NAOF2 orientation filter) and workflow 2 (with the NAOF2 orientation filter):

1. Aspect (45°)
2. efb (√2) + aspect (45°)
3. cmax (0.7) + efb (√2) + aspect (45°)

The aspect 45° filter keeps only pixels whose movement direction differs by at most 45° from the downslope direction of the terrain (aspect). The efb (√2) filter makes sure that the difference between the forward and backward positions does not exceed 1.41 (√2) oversampled pixels. The cmax filter keeps only pixels with a correlation score above 0.7, which makes it more likely that the block match is correct.

### Stacking

After filtering each image pair, the valid surviving pixels were stacked, and the median of u and of v was taken over only those valid pairs (each pixel must be valid in at least 5 pairs). This was done separately for each filter set. Then, the magnitude and angle were computed again from these median u and v values.

## Random forest

<figure id="Figure4">
<img src="https://github.com/UP-RS-ESP/up-rs-esp.github.io/raw/master/_posts/KhinSanWai_SlowMovingLandslides_figures/fig04_workflow_rf.png">
<figcaption><b>Figure 4.</b> Workflow of the random forest classification of new landslide scars (Sentinel-2, tile T19PGM).</figcaption>
</figure>

### Image selection for mapping new landslide scars with random forest

As input, one Sentinel-2 image before and one after the earthquake were used: the image of 12 February 2026 as the before-earthquake image and the image of 20 September 2026 as the after-earthquake image. These two images are from different seasons; however, because of the wet season, it was hard to find an after-earthquake image with little enough cloud cover.

Band 2 (blue), band 3 (green), band 4 (red), band 8 (near-infrared, NIR), band 11 (shortwave infrared, SWIR) and the scene classification layer (SCL) were used.

### Cloud mask, resampling and common mask

First, the SCL layer, band 11 and the DEM were resampled to 10 m. Nearest neighbor resampling was used for the SCL layer, because averaging class values is meaningless, and bilinear interpolation for B11 and the DEM. Then, SCL classes 0, 1, 3, 8, 9 and 10 were set to invalid in each image. The valid share of the area of interest was 96.6% in the before image and 83.1% in the after image. Finally, a common mask was created that keeps only the pixels valid on both dates, which leaves 80.4% of the area of interest usable.

### Spectral bands, indices and slope

The normalized difference vegetation index (NDVI), normalized difference water index (NDWI) and bare soil index (BSI) were calculated for each date, and the difference NDVI (dNDVI) between the two dates. Slope was also used as a feature, because landslide scars occur on steep terrain, so it can help to separate scars from flat areas.

In total, 18 features were used for training:

- Bands 1-5: B02, B03, B04, B08, B11 (before).
- Bands 6-10: B02, B03, B04, B08, B11 (after).
- Bands 11-16: NDVI, NDWI, BSI (before and after).
- Band 17: dNDVI.
- Band 18: slope.

These features were stacked and stored in a GeoTIFF file.

### Drawing training polygons

The training polygons were drawn in QGIS with the attribute fields label (1 = new landslide scar, 0 = not a new scar), before (land cover in the before image) and after (land cover in the after image). The before and after fields were only used to report errors per land-cover transition, never as model input. The final training set contains 281 polygons: 186 with label 0 and 95 with label 1.

### Pixel extraction

After drawing the training polygons, the values of each pixel were extracted from the stacked features, together with the feature ID, label, before and after fields. The feature ID was used to split the training and testing data, so that training and testing pixels never come from the same polygon (avoiding spatial similarity). This gave 110,464 pixels with label 0 and 2,121 pixels with label 1. Because of this large class imbalance, label 1 received a larger weight (Equation 7), and label 0 was capped at a maximum of 200 pixels per polygon so that these pixels do not dominate the model ([Table 3](#table3)). After capping, label 0 has only 25,094 pixels.

The class weight was set to class_weight = 'balanced' in scikit-learn [19]:

$$
w_{c} = \frac{n_{total}}{2 \cdot n_{c}} \qquad (7)
$$

where $$n_{total}$$ is the total number of training pixels and $$n_{c}$$ is the number of pixels in class c.

**Table 3.** Number of training pixels per label and land-cover transition before and after capping label 0 at 200 pixels per polygon.

| Label | Transition (before → after) | Pixels before capping | Pixels after capping |
|--------|-----------------------------|------------------|------------------|
| 0         | forest → sparse_cloud           | 5,955                     | 3,091                    |
| 0         | sparse_vege → cloud             | 5,072                     | 2,870                    |
| 0         | city → city                     | 22,802                    | 2,800                    |
| 0         | forest → cloud                  | 4,865                     | 2,715                    |
| 0         | forest → forest                 | 5,698                     | 2,536                    |
| 1         | forest → bare                   | 1,862                     | 1,862                    |
| 0         | sea → sea                       | 51,214                    | 1,600                    |
| 0         | cloud → forest                  | 4,885                     | 1,555                    |
| 0         | soil_bare → sparse_vege         | 1,774                     | 1,413                    |
| 0         | sparse_vege → cloud_shadow      | 1,702                     | 1,315                    |
| 0         | sparse_vege → sparse_cloud      | 1,684                     | 800                      |
| 0         | soil_bare → sparse_cloud        | 851                       | 744                      |
| 0         | soil_bare → soil_bare           | 736                       | 703                      |
| 0         | forest → cloud_shadow           | 823                       | 588                      |
| 0         | soil_bare → cloud               | 537                       | 505                      |
| 0         | road → road                     | 501                       | 501                      |
| 0         | cloud_shadow → forest           | 301                       | 301                      |
| 0         | bare → bare                     | 285                       | 285                      |
| 0         | sparse_vege → sparse_vege       | 288                       | 281                      |
| 0         | soil_bare → cloud_shadow        | 267                       | 267                      |
| 1         | sparse_vege → bare              | 259                       | 259                      |
| 0         | cloud → sparse_cloud            | 199                       | 199                      |
| 0         | road → sparse_cloud             | 25                        | 25                       |
{: #table3 }

### Training and validation

Model performance was assessed with 5-fold cross-validation of a random forest [20] with 500 trees. StratifiedGroupKFold was used so that every fold gets a similar share of scar pixels and all pixels of a polygon stay in the same fold, which avoids data leakage. Finally, several probability thresholds (0.5–0.9) were tested, where pixels above the threshold are classified as scar pixels.

### Final model and generating prediction map

While the cross-validation results were used to measure the model's performance, all 27,215 capped pixels were used to train the final model for the prediction map. The model was then saved and applied to the whole image to generate a binary map (1 = scar, 0 = non-scar).

# Results

Both block matching workflows produced signals where slow-moving landslides could be. Before filtering, the signals covered almost the whole map. However, the amount of signal decreased with each filter step, and the cmax filter removed many unclear signals ([Figures 5](#Figure5) and [6](#Figure6)). The higher magnitudes after the aspect filter (panel b) appear where at least five pairs agree on a downslope direction, while the remaining pairs point in other directions and pull the unfiltered median (panel a) towards zero.

[Figure 7](#Figure7) shows how the signals change with different cmax values. A cmax of 0.7 was chosen in both workflows to make sure that the remaining signals are strong enough to be called landslides. For stacking, each pixel had to have at least 5 valid pairs out of the 15 stacked pairs to produce the final u, v and magnitude maps. [Figure 7](#Figure7) also shows the number of valid pairs for each signal.

<figure id="Figure5">
<img src="https://github.com/UP-RS-ESP/up-rs-esp.github.io/raw/master/_posts/KhinSanWai_SlowMovingLandslides_figures/fig05_wf1_magnitude.jpg">
<figcaption><b>Figure 5.</b> Workflow 1 (raw reflectance): stacked velocity magnitude (median of 15 image pairs) in the detail area for (a) no filter, (b) aspect 45°, (c) aspect 45° + efb √2 and (d) aspect 45° + efb √2 + cmax 0.7. Pixels below 0.1 m/yr are not shown. Basemap: Esri World Imagery; hillshade: Copernicus GLO-30 DEM [12].</figcaption>
</figure>

<figure id="Figure6">
<img src="https://github.com/UP-RS-ESP/up-rs-esp.github.io/raw/master/_posts/KhinSanWai_SlowMovingLandslides_figures/fig06_wf2_magnitude.jpg">
<figcaption><b>Figure 6.</b> Workflow 2 (NAOF2 orientation filter): stacked velocity magnitude (median of 15 image pairs) in the detail area for (a) no filter, (b) aspect 45°, (c) aspect 45° + efb √2 and (d) aspect 45° + efb √2 + cmax 0.7. Pixels below 0.1 m/yr are not shown. Basemap: Esri World Imagery; hillshade: Copernicus GLO-30 DEM [12].</figcaption>
</figure>

In workflow 1, many signals remained on the map even after the aspect 45°, efb √2 and cmax 0.7 filters, and it was very hard to check every spot in detail in the whole image, not only in the subset shown here. In workflow 2 with the NAOF2 orientation filter, however, only a few signals survived, so almost every signal in the image could be inspected in detail and checked for whether it was correct ([Figure 6](#Figure6)). For example, for the zoom images in [Figure 8](#Figure8), each signal location was checked in Google Earth in 3D view, and most of the signals from workflow 2 matched places on the ground where a landslide could be.

<figure id="Figure7">
<img src="https://github.com/UP-RS-ESP/up-rs-esp.github.io/raw/master/_posts/KhinSanWai_SlowMovingLandslides_figures/fig07_cmax.jpg">
<figcaption><b>Figure 7.</b> Workflow 2 with aspect 45° + efb √2 and cmax thresholds of 0.5 (a, b), 0.6 (c, d) and 0.7 (e, f): velocity magnitude (left) and number of valid image pairs per pixel (right).</figcaption>
</figure>

<figure id="Figure8">
<img src="https://github.com/UP-RS-ESP/up-rs-esp.github.io/raw/master/_posts/KhinSanWai_SlowMovingLandslides_figures/fig08_zooms.jpg">
<figcaption><b>Figure 8.</b> Signal locations of workflow 2 (aspect 45° + efb √2 + cmax 0.7) in the detail area, with Google Earth views of each location and their imagery dates.</figcaption>
</figure>

## Random forest

Accuracy was estimated with 5-fold spatial cross-validation grouped by polygon, and all metrics were computed from out-of-fold predictions at different probability thresholds (0.5–0.9). As the threshold goes up, precision rises and recall falls. In the end, 0.7 was chosen, because precision rises from 0.836 to 0.930 while recall falls from 0.745 to 0.536, and fewer false alarms matter more over a large map with millions of pixels.

In the 5-fold spatial cross-validation with a probability threshold of 0.7, only 1,136 of the 2,121 scar pixels were predicted as scars, and 985 scar pixels were missed ([Table 4](#table4)). So the predicted scars are reliable (93% correct), but about half of the scar pixels are missed ([Table 5](#table5)).

**Table 4.** Confusion matrix of the out-of-fold predictions (5-fold spatial cross-validation, probability threshold 0.7).

|               | Predicted non-scar | Predicted scar |
|---------------|------------------------|--------------------|
| True non-scar | 25,009                 | 85                 |
| True scar     | 985                    | 1,136              |
{: #table4 }

**Table 5.** Classification report of the out-of-fold predictions (5-fold spatial cross-validation, probability threshold 0.7).

|                  | Precision | Recall | F1-score |
|------------------|---------------|------------|--------------|
| Non-scar         | 0.962         | 0.997      | 0.979        |
| Scar             | 0.930         | 0.536      | 0.680        |
| Macro average    | 0.946         | 0.766      | 0.829        |
| Weighted average | 0.960         | 0.961      | 0.956        |
{: #table5 }

The out-of-fold predictions at a threshold of 0.7 were also evaluated separately for each land-cover transition recorded in the training polygons. For the two scar classes, 62% of the pixels where sparse vegetation changed to a landslide scar and 52% of the pixels where forest changed to a landslide scar were correctly detected. Among the non-scar classes, most false alarms were in old landslide scars that were already bare before the earthquake (bare → bare): 6.0% of these pixels were classified as new scars. This is expected, because old and new scars look the same in the after image and can only be separated by the before image. Residual clouds that the SCL mask had missed caused a smaller share of false alarms (forest → cloud: 1.4%, sparse vegetation → cloud: 0.8%). All other transitions, including stable forest, sea, urban areas, roads and bare soil, had false-alarm rates below 0.2%.

When the areas with slow-moving landslide signals were compared with the scar map, it was very difficult to answer whether the slow-moving landslides detected before the earthquake failed during the earthquake and whether the RF map of earthquake scars captures them. Some predicted scars lie on top of slow-moving landslide signals, but because the random forest model has a low recall for the scar class (0.536) and produces false alarms, it is hard to say whether these are real scars or false alarms.

# Discussion

Slow-moving landslides creep gradually (millimeters to meters per year) and usually keep their topsoil and vegetation cover without dramatic spectral changes, so visual satellite inspection or simple vegetation-index (NDVI) change detection often fails to detect them [2]. This is why I used block matching. However, my study region is densely vegetated, which makes matching blocks between two images difficult and produces many false signals. Clouds in the images add even more false signals.

Even though NAOF2 removes uniform brightness and contrast differences, it does not remove changes in shading or shadows, because a shadow changes the texture locally, not uniformly. That is why I chose image pairs with a sun azimuth difference of at most 10° for the NAOF2 workflow, so that the illumination is similar. The 10° limit was my own choice, and I did not test other values, so the data cannot show what happens above 10°.

I also calculated the sun elevation difference between the image pairs ([Table 1](#table1)), but I did not use it to choose the pairs, because I assumed that it mainly controls the brightness, which the Pearson correlation and the NAOF2 filter already handle. Still, the elevation difference can change the length of the shadows on the ground and therefore affect the tracking.

I did not compare the tracking signals of B4 and B8 either; I only ran B4 to save computing time. However, the band can easily be changed in the pipeline, or both bands can be run.

I also think that an edge-peak filter should be added right after the GPU block matching. If the u or v offset is ±7 osp pixels (the edge of the search window), the best match was not necessarily found at that location; it could lie outside the search window, so the match is unreliable. Filtering out these pixels, or another solution such as a larger search radius, could give better results. In addition, I did not compare cmax with cmean. This can cause problems when there are two similar correlation peaks in the search window, which makes the matched block less trustworthy.

The random forest results also have several limitations. First, the model needs more training data: only 95 scar polygons (2,121 pixels) were available, and about half of the scar pixels were missed in the cross-validation. Second, the images contained many clouds, and the SCL cloud mask did not remove all cloudy pixels, so some clouds remained in the images and caused false alarms (forest → cloud 1.4%, sparse vegetation → cloud 0.8%). Third, the before and after images are from different seasons (February and September), so part of the spectral change may come from seasonal vegetation changes rather than from new scars. Finally, old scars that were already bare before the earthquake were sometimes classified as new scars (6.0% of these pixels), because they can only be separated from new scars by the before image.

The precision in [Table 5](#table5) is probably overestimated, because I measured it on capped training data, where scars make up 7.8% of the pixels. On the full map, where scars are much rarer, the share of false alarms among predicted scars will be higher.

# Conclusion

Slow-moving landslides pose severe socioeconomic hazards, can suddenly fail catastrophically, and are technically challenging to detect and monitor over the long term. In this project, Sentinel-2 block matching was used to detect slow-moving landslides in north-central Venezuela before the June 2026 earthquakes, and a random forest classifier was used to map the landslide scars caused by the earthquakes.

Coming back to the four research questions, block matching can detect candidate slow-moving landslides in the study area before the earthquake, but only after strict filtering. The main limitations of block matching in this region are the dense vegetation, the cloud cover, the search window, which limits the maximum detectable velocity to about 1.25–1.67 m/yr, and the long computing time. Applying the NAOF2 orientation filter before block matching strongly reduced the number of signals compared with raw reflectance, so almost every remaining signal could be checked, and most of them matched possible landslide locations in Google Earth. However, it was not possible to answer whether the detected slow-moving landslides failed during the earthquake, because the random forest map missed about half of the scar pixels and produced false alarms.

In future work, an edge-peak filter, more training data and images with less cloud cover could improve both workflows.

# Appendix



# References

[1] Lacroix, P., Handwerger, A. L., and Bièvre, G.: Life and death of slow-moving landslides, Nature Reviews Earth & Environment, 1, 404–419, https://doi.org/10.1038/s43017-020-0072-8, 2020.

[2] Van Wyk de Vries, M., Arrell, K., Basyal, G. K., Densmore, A. L., Dunant, A., Harvey, E. L., Jimee, G. K., Kincey, M. E., Li, S., Pujara, D. S., Shrestha, R., Rosser, N. J., and Dadson, S. J.: Detection of slow-moving landslides through automated monitoring of surface deformation using Sentinel-2 satellite imagery, Earth Surface Processes and Landforms, 49, 1397–1410, https://doi.org/10.1002/esp.5775, 2024.

[3] Ferrer, J. V., Samprogna Mohor, G., Dewitte, O., Pánek, T., Reyes-Carmona, C., Handwerger, A. L., Hürlimann, M., Köhler, L., Teshebaeva, K., Thieken, A. H., Tsou, C.-Y., Urgilez Vinueza, A., Demurtas, V., Zhang, Y., Zhao, C., Marwan, N., Kurths, J., and Korup, O.: Human settlement pressure drives slow-moving landslide exposure, Earth's Future, 12, e2024EF004830, https://doi.org/10.1029/2024EF004830, 2024.

[4] Nava, L., Van Wyk de Vries, M., and Bell, L. E.: A workflow to identify and monitor slow-moving landslides through spaceborne optical feature tracking, Natural Hazards and Earth System Sciences, 26, 2305–2318, https://doi.org/10.5194/nhess-26-2305-2026, 2026.

[5] Ghaderpour, E., Masciulli, C., Zocchi, M., Bozzano, F., Scarascia Mugnozza, G., and Mazzanti, P.: Estimating reactivation times and velocities of slow-moving landslides via PS-InSAR and their relationship with precipitation in Central Italy, Remote Sensing, 16, 3055, https://doi.org/10.3390/rs16163055, 2024.

[6] Mueting, A. and Bookhagen, B.: Tracking slow-moving landslides with PlanetScope data: new perspectives on the satellite's perspective, Earth Surface Dynamics, 12, 1121–1143, https://doi.org/10.5194/esurf-12-1121-2024, 2024.

[7] Bhuyan, K., Rana, K., Ozturk, U., Nava, L., Rosi, A., and Meena, S. R.: Towards automatic delineation of landslide source and runout, Engineering Geology, 345, 107866, https://doi.org/10.1016/j.enggeo.2024.107866, 2025.

[8] U.S. Geological Survey: 2026 Venezuela sequence earthquake-triggered landslide hazards, https://www.usgs.gov/programs/landslide-hazards/science/2026-venezuela-sequence-earthquake-triggered-landslide-hazards, last access: 7 December 2026.

[9] Van Wyk de Vries, M. and Wickert, A. D.: Glacier Image Velocimetry: an open-source toolbox for easy and rapid calculation of high-resolution glacier velocity fields, The Cryosphere, 15, 2115–2132, https://doi.org/10.5194/tc-15-2115-2021, 2021.

[10] Villamizar, A., Buroz Castillo, E., Lairet Centeno, R., and Gómez, J. A. (Eds.): Primer Reporte Académico de Cambio Climático de Venezuela (PRACC), ACFIMAN-SACC, Caracas, Venezuela, ISBN 978-980-6195-56-1, http://hdl.handle.net/10872/18464, 2018.

[11] Larsen, M. C. and Wieczorek, G. F.: Geomorphic effects of large debris flows and flash floods, northern Venezuela, 1999, Zeitschrift für Geomorphologie, Supplementband, https://stri-apps.si.edu/docs/publications/pdfs/Larsen-Wieczorek-2006.pdf, 2006.

[12] European Space Agency: Copernicus DEM – Global and European Digital Elevation Model (GLO-30), https://doi.org/10.5270/ESA-c5d3d65.

[13] Drusch, M., Del Bello, U., Carlier, S., Colin, O., Fernandez, V., Gascon, F., Hoersch, B., Isola, C., Laberinti, P., Martimort, P., Meygret, A., Spoto, F., Sy, O., Marchese, F., and Bargellini, P.: Sentinel-2: ESA's optical high-resolution mission for GMES operational services, Remote Sensing of Environment, 120, 25–36, https://doi.org/10.1016/j.rse.2011.11.026, 2012.

[14] Congedo, L.: Semi-Automatic Classification Plugin: a Python tool for the download and processing of remote sensing images in QGIS, Journal of Open Source Software, 6, 3172, https://doi.org/10.21105/joss.03172, 2021.

[15] Gorelick, N., Hancher, M., Dixon, M., Ilyushchenko, S., Thau, D., and Moore, R.: Google Earth Engine: planetary-scale geospatial analysis for everyone, Remote Sensing of Environment, 202, 18–27, https://doi.org/10.1016/j.rse.2017.06.031, 2017.

[16] Holmgren, W. F., Hansen, C. W., and Mikofski, M. A.: pvlib python: a python package for modeling solar energy systems, Journal of Open Source Software, 3, 884, https://doi.org/10.21105/joss.00884, 2018.

[17] Reda, I. and Andreas, A.: Solar position algorithm for solar radiation applications, Solar Energy, 76, 577–589, https://doi.org/10.1016/j.solener.2003.12.003, 2004.

[18] Rheinwalt, A.: numba_cuda_block_matching, GitHub repository, https://github.com/UP-RS-ESP/numba_cuda_block_matching, last access: 7 December 2026.

[19] Pedregosa, F., Varoquaux, G., Gramfort, A., Michel, V., Thirion, B., Grisel, O., Blondel, M., Prettenhofer, P., Weiss, R., Dubourg, V., Vanderplas, J., Passos, A., Cournapeau, D., Brucher, M., Perrot, M., and Duchesnay, É.: Scikit-learn: machine learning in Python, Journal of Machine Learning Research, 12, 2825–2830, 2011.

[20] Breiman, L.: Random forests, Machine Learning, 45, 5–32, https://doi.org/10.1023/A:1010933404324, 2001.

[21] Wieczorek, G. F., Larsen, M. C., Eaton, L. S., Morgan, B. A., and Blair, J. L.: Debris-flow and flooding hazards associated with the December 1999 storm in coastal Venezuela and strategies for mitigation, U.S. Geological Survey Open-File Report 01-144, https://doi.org/10.3133/ofr01144, 2001.

[22] Widrow, B. and Kollár, I.: Quantization Noise: Roundoff Error in Digital Computation, Signal Processing, Control, and Communications, Cambridge University Press, Cambridge, https://doi.org/10.1017/CBO9780511754661, 2008.

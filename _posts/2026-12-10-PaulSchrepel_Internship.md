---
title: "Boulders in the Trishuli valley, Nepal: mapping, automatic detection and change across the outburst floods of 2025 and 2026"
author: "Paul Schrepel"
author_profile: true
date: 2026-12-10
toc: true
toc_sticky: true
toc_label: "Boulders in the Trishuli valley, Nepal"
header:
  overlay_image: https://github.com/UP-RS-ESP/up-rs-esp.github.io/raw/master/_posts/Internship_PaulSchrepel_figures/header.jpg
  overlay_filter: 0.3
  caption: "1.1 km of the Trishuli at km 23.2 to 24.3 before and after the flood of 26 August 2026, above vantor_pre, below vantor_post, straightened along the river kilometrage (imagery: Vantor)"
read_time: false
tags:
  - boulder mapping
  - instance segmentation
  - outburst floods
  - Trishuli
---

This report analyses how boulder size changes downstream along 68 km of the Bhote Koshi and the Trishuli in Rasuwa, Nepal, and whether the outburst floods of July 2025 and August 2026 changed the bed. Furthermore an instance segmentation model was trained to map the boulders automatically.

*This internship was supervised by Prof. Dr. Bodo Bookhagen.*

# 1. Introduction

On the morning of 26 August 2026 a rock and ice avalanche broke away below Langtang Lirung in the upper Lhende Khola catchment on the China-Nepal border and ran into the Bhote Koshi. Early seismic estimates put its volume between 197 and 492 million cubic metres, which would make it the largest rock and ice avalanche ever recorded. The flood travelled at up to 164 km/h and reached Timure about sixteen minutes after the collapse. It destroyed Timure and Syabrubesi, swept away 41 bridges, damaged twelve hydropower projects along the river, and 88 km downstream at Galchhi the Trishuli still rose by about nine metres in thirty minutes. The National Disaster Risk Reduction and Management Authority confirmed 987 dead and 3916 missing by 1 September 2026 and 1451 dead by 21 September, which makes this the most fatal flood in the recorded history of Nepal (CLaSH, 2026).

A flood of this size is able to move the coarsest material in a river bed. Boulders with sizes over 10 m are common in the Trishuli and the neighbouring Sunkoshi, where they have rested in the bed for several thousand years (Huber et al., 2020). They set the roughness of the channel, they hold the bed against incision and the channel adjusts its cross section and its slope to them, so the coarse fraction decides how the next flood behaves as much as it records the last one. They are a hazard in themselves as well, destructive while they move and hard to shift once they come to rest, which is why it is important to keep track of where they lie and which of them have moved (Shobe et al., 2021).

To analyse these movements the boulders first have to be mapped. Five satellite scenes of this valley were available. Three of them cover 26 km of the Trishuli river and bracket the smaller flood of July 2025, when a supraglacial lake above Rasuwagadhi burst (ekantipur, 2025); the other two cover 68 km of river, the 26 km of the first three included, before and after the flood of August 2026. Mapping boulders by hand from satellite imagery is slow and labour intensive. The three scenes that were mapped first produced about three thousand outlines alone, and the two others cover more than twice that length twice over.

This work therefore had three aims:

1. To build a detection model that finds the boulders and draws their outlines on its own, to automate and speed up the mapping.
2. To measure whether boulder size decreases downstream in this valley.
3. To check whether the river bed changed or single boulders moved across the two floods.

# 2. Study area and data

The study area is the valley of the Bhote Koshi and the Trishuli in Rasuwa district, north of Kathmandu. It begins at the Nepal-China border at Rasuwagadhi and runs south past Timure and Syabrubesi, where the Langtang Khola joins, and further past Dhunche and Betrawati to Bidur, also known as Trishuli Bazaar. The upper part of the river is called Bhote Koshi and the lower part Trishuli. The mapped stretch is 68.4 km long and lies between 27.89° and 28.28° north and between 85.14° and 85.38° east ([Figure 1](#Figure1)).

The valley is steep and narrow over most of this distance and the channel is confined between rock walls and terraces. The bed is 70 m wide in the median kilometre and nowhere wider than 174 m. The river falls 1378 m over the 68.4 km, on average 2.0 %, but not evenly. Over the upper 40 km the gradient is 21 to 37 m per kilometre, it drops between km 40 and km 50 and runs at 4 to 6 m per kilometre over the last 15 km (ESA, 2024).

I worked with five satellite scenes, and all mapping in this report was done on them. The first three are named after their month of acquisition, mar (3 March 2025), nov (4 November 2025) and feb (5 February 2026). They cover the lower 26 km of the study area, and the first two of them lie before and after the flood of July 2025. The two others are named after the imagery provider, Vantor. They became available about six weeks later, cover the river over its whole length, and show it before and after the flood of August 2026. They are called vantor_pre and vantor_post. [Table 1](#table1) lists them with their dates, their resolution and the area that was searched for boulders.

**Table 1.** The five satellite scenes. The checked area is the corridor that was searched for boulders.

| Scene | Date | Resolution | Band used | River km | Checked area |
|---|---|---|---|---|---|
| mar | 3 Mar 2025 | 0.327 m/px | panchromatic | 40.6 to 65.2 | 2.00 km² |
| nov | 4 Nov 2025 | 0.466 m/px | panchromatic | 40.4 to 66.7 | 2.32 km² |
| feb | 5 Feb 2026 | 0.352 m/px | panchromatic | 47.7 to 66.7 | 1.73 km² |
| vantor_pre | before 26 Aug 2026 | 0.455 m/px | true colour | 0 to 68.4 | 4.29 km² |
| vantor_post | after 26 Aug 2026 | 0.355 m/px | true colour | 0 to 68.4 | 10.59 km² |
{: #table1 }

All work is done on a single brightness band. For the three older scenes that is the panchromatic image they were delivered with, for the Vantor scenes the three colour bands averaged. A boulder differs from the gravel around it in brightness and not in colour, and the average keeps all five scenes on the same kind of input. The Vantor scenes carry no acquisition date, so vantor_pre can only be placed between 5 February and 26 August 2026 and vantor_post after 26 August 2026.

The later Vantor scene has two gaps. Between km 28.25 and km 44.30 the delivered file holds no image at all, 16 km of river for which the earlier scene has imagery. Image sharpness is not constant within the Vantor scenes either. Upstream of km 47.5 the imagery is visibly blurrier, although the nominal pixel size stays the same. Kilometres are counted from the border downstream throughout this report, so upstream always means a smaller kilometre.

All five scenes are delivered in the same coordinate system, UTM zone 45N, but they do not lie exactly on top of each other. The two Vantor scenes match each other, which is to be expected from two products of the same provider, while the three older scenes are shifted against each other by up to 140 m along the valley and lie 30 to 44 m south of the Vantor scenes. How this offset was measured and removed is described in section 3.7.

<figure id="Figure1">
<img src="https://github.com/UP-RS-ESP/up-rs-esp.github.io/raw/master/_posts/Internship_PaulSchrepel_figures/fig01_study_area.jpg">
<figcaption><b>Figure 1.</b> Left: location of the study area. Middle: river corridor with kilometre marks and settlements, white dotted line as the China-Nepal border. Right: the stretch each scene covers (background: Esri relief and imagery, boundaries and places: OpenStreetMap).</figcaption>
</figure>

# 3. Methods

## 3.1 Corridor and river kilometres

Only the river bed is of interest, not the slopes above it, so I first drew a corridor polygon for every scene, following the water and the gravel bars. All searching, counting and area normalising happens inside these corridors ([Figure 2](#Figure2)).

All results are reported against a river kilometre, and the same kilometre has to mean the same place in every scene. The kilometrage is built only once, from the corridor of vantor_pre, because that is the one scene whose corridor covers the full 68.4 km without a gap, and all five scenes then use it. That corridor is rasterized to a 10 m grid, every cell is connected to its neighbours, and the kilometre of a cell is the length of the shortest path through the grid to the upstream end, so km 0 lies at the border and km 68.4 at the lower end of the imagery.

Every boulder of every scene takes the kilometre of the nearest cell of that grid, which is the same place in all five scenes. The outlines lie 4 m from the nearest cell in the median, so this barely moves a boulder along the river ([Figure 3](#Figure3)).

<figure id="Figure2">
<img src="https://github.com/UP-RS-ESP/up-rs-esp.github.io/raw/master/_posts/Internship_PaulSchrepel_figures/fig02_corridor.jpg">
<figcaption><b>Figure 2.</b> The same 840 m of river at km 55 in all five scenes. Shaded: the corridor of that scene. Dashed: the path the kilometre is measured along. Solid: its marks every 250 m, identical in all five panels.</figcaption>
</figure>

<figure id="Figure3">
<img src="https://github.com/UP-RS-ESP/up-rs-esp.github.io/raw/master/_posts/Internship_PaulSchrepel_figures/fig03_kilometrage.jpg">
<figcaption><b>Figure 3.</b> The kilometrage between km 52 and km 55. Left: the cells of the 10 m grid, coloured by their kilometre, with the path through them in black. Right: the red box on the left imagery, with four boulder outlines and a line from each to the cell it takes its kilometre from.</figcaption>
</figure>

## 3.2 Mapping the first three Trishuli scenes

The mapping covers every boulder from 3.5 m upwards. 3.5 m is the smallest size that can still be outlined reliably in the coarsest of the three scenes, where it is 7.5 px across. Every precision and recall in this section is measured against my own hand mapping and correction.

The first attempt was OrthoSAM (Chan et al., 2026), a tool for grain size analysis that builds on the Segment Anything Model and is available on GitHub. It cuts an orthophoto into tiles, places a regular grid of prompt points on each tile, lets the segmentation model draw an object around every point, and keeps the masks that survive a set of filters. The tool therefore had to find the boulders itself. I tried several settings, with different point spacings and different filters on area, shape and mask quality, but none of them changed the picture. On nov the tool delivered 1965 outlines, with a precision of 0.18 at a recall of 0.49 above 4 m, the smallest size the run was scored at.

In the second attempt I replaced the grid by seedpoints that I set by hand on every object that looked like a boulder, so that the tool no longer had to find anything and only had to draw an outline around a given point. Even then only 0.48 of the points in nov, 0.69 in mar and 0.76 in feb gave an outline that could be kept. The reason behind these poor results is that Chan et al. (2026) give a detection limit of 30 px diameter for a recall above 0.9. The objects here are simply smaller than what the tool is built for.

I then looked at every outline of these three scenes once by hand, corrected it where it was wrong and added one where it was missing. They are stored as a polygon in UTM 45N with its source, its river kilometre and its size. Size is given as the area-equivalent diameter, the diameter of a circle with the same area as the outline, measured on the visible top face of the boulder.

This pass produced 3168 outlines, and they are used as training data for the next step.

## 3.3 The three networks

I trained three instance segmentation networks on them. Instance segmentation means that the network does not only mark which pixels show a boulder, but separates the boulders from each other, so that every object comes out as its own outline with its own size. I chose the three in [Table 2](#table2) after checking and testing different options.

**Table 2.** The three architectures.

| Architecture | Pretrained on | How objects are formed |
|---|---|---|
| Cellpose, U-Net encoder | ImageGrains 2.0 | flow field, pixels flow into sinks |
| Cellpose-SAM, ViT-L encoder | ImageGrains 2.0 | the same, different encoder |
| Mask R-CNN, ResNet-50 FPN | COCO | box proposals, then a mask in each box |
{: #table2 }

The two Cellpose models do not classify pixels. For every pixel they predict a vector that points towards the centre of the object it belongs to, and the pixels whose vectors run into the same sink become one instance, so two boulders that touch stay apart. They differ only in the encoder, a convolutional U-Net in the one case and a vision transformer of the Segment Anything family in the other (Pachitariu et al., 2025), and both start from the ImageGrains 2.0 release (Mair et al., 2026), which is Cellpose retrained on more than 29000 hand drawn grains in fluvial gravel, proglacial deposits and computer tomography scans of till and marine sand.

Mask R-CNN works the other way round (He et al., 2017). It first proposes rectangles that might hold an object, then fits each rectangle around what it found and predicts a mask inside it. It starts from weights trained on everyday photographs.

The three fail in different places, which is why I keep all three and let them vote. An object counts as a boulder when at least two of the three drew it. From 10 m upwards one network is enough, because a single vote on a large object is usually a boulder and I want to increase the recall of especially these big boulders. Nothing below 3.5 m is trained on or scored. I did not set these rules at random but read them off the fold models during the whole training process (section 4).

## 3.4 Training data and training

Every scene is resampled to 0.125 m/px and cut into tiles of 1024 px with 256 px overlap, which is 128 m of ground per tile ([Figure 4](#Figure4)). This must be done because Mask R-CNN draws its mask on a coarse grid inside each box, and at the delivered resolution a boulder of 3.5 m is 8 to 11 px wide, too little to come out as an outline at all. The resampling also puts all five scenes on one common grid. A test on the same window showed that the finer resolution found roughly twice the boulders.

Training crops of 384 px are cut out of these tiles in two ways. One crop is taken for every mapped boulder, shifted randomly off centre by up to a quarter of its own width, and further crops at a random position in the corridor serve as background examples, three for every ten boulders ([Figure 4](#Figure4)). Only positions where the whole crop lies in inspected ground are used. Augmentation is rotation and flipping for all three, plus random gain and offset for Cellpose-SAM, which makes it less dependent on absolute brightness.

All three architectures get the same training budget of 37,500 crops. The two Cellpose models draw 250 crops in each of 150 epochs, Mask R-CNN runs 18750 iterations at a batch size of two. The Cellpose U-Net is trained at a learning rate of 0.2 with a step down in the last fifty epochs and a weight decay of 1e-5, Cellpose-SAM at 1e-5 with a weight decay of 0.1, and Mask R-CNN at 0.0025.

<figure id="Figure4">
<img src="https://github.com/UP-RS-ESP/up-rs-esp.github.io/raw/master/_posts/Internship_PaulSchrepel_figures/fig04_tiles.png">
<figcaption><b>Figure 4.</b> Left: the tiles over 840 m of corridor, 1024 px. Middle: the tile marked in red, with the outlines in red, the edge of the corridor in blue and four training crops in yellow. Right: those four crops.</figcaption>
</figure>

The training data is split along the river for all scenes at the same kilometres to train four different folds. That makes it possible to measure the rules of the combination instead of setting them at random, how many votes an object needs, from which size one vote is enough, and at which confidence threshold each architecture is read. For every architecture the four-fold models are scored on the quarter they have not seen, and the checkpoint that is best on average over the four is the one used afterwards.

With those decisions made, one model per architecture is trained on everything except the test data, so that the model that is finally applied has seen as much of the valley as possible.

## 3.5 Mapping the two Vantor scenes

I applied the three trained models to both Vantor scenes, combined their votes with the rule from section 3.3, and looked at every object they proposed and, where necessary, deleted, redrew, or added it.

The resulting outlines from the network and my correction are used in the analysis in section 5, together with the hand drawn outlines of the three older scenes.

## 3.6 Second training on all five scenes

After the check, the two Vantor mappings were available as training data as well, which more than doubles the material and, more importantly, adds large boulders (301 outlines above 10 m against 80 in the three older scenes). I therefore repeated the whole training on all five scenes, with the same architectures, the same budget and the same fold logic, to get a model that can be applied to future imagery of this river.

I had to rebuild the split for this, because the training data now consists of three kinds of ground that look different and are mapped to a different level of detail. The first is the 26 km that mar, nov and feb cover, the second is the part of the Vantor imagery downstream of km 47.5, which is sharp, and the third the part upstream of it, which is blurred and in which small boulders could not be seen and mapped very well. A split that ignored this could put, for instance, all blurred ground into one fold.

I therefore took out ten test pieces of 1 km first, one per equal share of the three kinds of ground, each with a buffer of 200 m so that no training tile overlaps them. The rest was cut into blocks of 1 km and spread over the four folds within each kind of ground, which gives 989 to 1097 outlines per fold ([Figure 5](#Figure5)).

<figure id="Figure5">
<img src="https://github.com/UP-RS-ESP/up-rs-esp.github.io/raw/master/_posts/Internship_PaulSchrepel_figures/fig05_split.png">
<figcaption><b>Figure 5.</b> The split along the river, one bar per scene. Black: the test pieces, left out of every training. Grey: their buffers. White: ground the scene does not reach. Two neighbouring blocks that fell to the same fold look like one wider band.</figcaption>
</figure>

## 3.7 The offset between the scenes

All five scenes are delivered in UTM 45N, but their georeferencing differs. For the river kilometre of a boulder the offset hardly matters, 40 m on an axis of 68 km, but for everything that compares two scenes boulder by boulder it decides the result.

I measured the offset on the boulders above 6 m, which are drawn in both scenes and cannot be confused with their neighbours. In windows of a few kilometres along the river I took the shift that brings the most boulders of one scene onto a boulder of the other, and because the offset grows downstream a straight line through those windows gives one shift for every kilometre of river ([Figure 6](#Figure6)).

Between the three mapped scenes the offset is 4 to 10 m, between them and the Vantor scenes 30 to 44 m, and it is almost entirely a shift to the north, since the component to the east stays below 8 m everywhere. After the correction the boulders that belong together lie 1.2 to 2.4 m apart in the median, which shows that this method worked.

<figure id="Figure6">
<img src="https://github.com/UP-RS-ESP/up-rs-esp.github.io/raw/master/_posts/Internship_PaulSchrepel_figures/fig06_offset.jpg">
<figcaption><b>Figure 6.</b> Left: the shift measured in every window, filled symbols and solid lines to the north, open symbols and dashed lines to the east, with the fitted line. Right: the original places and beside it after the correction.</figcaption>
</figure>

# 4. Results of the detection

I applied the three models trained on the mapped scenes to both Vantor scenes and checked every object they proposed by hand, as described in section 3.5. In vantor_pre 1027 objects were shown, 28 of them were wrong and 505 boulders were added, which gives a precision of 0.973 and a recall of 0.664. For vantor_post the two values are 0.838 and 0.845. The numbers also show how much the sharpness-difference ([Figure 7](#Figure7)) of the imagery matters: in vantor_pre the recall is 0.931 downstream of km 47.5 and 0.404 upstream of it, although the pixel size is the same. In vantor_post the precision is 0.943 on the 24 km below the image gap and 0.556 on the 21 km above it.

The final model, which was trained on all five scenes, was scored on the ten test pieces (1019 boulders), none of which was used in any training or fold. The three architectures reach almost the same AP but make different errors, the reason for applying the vote. The U-Net draws the fewest objects and gets the highest share of them right, Cellpose-SAM draws the most. The vote of the three reaches an AP of 0.663, higher than each of them on its own ([Table 3](#table3)).

**Table 3.** The three networks after training on all five scenes, on the ten test pieces. AP is TP / (TP + FP + FN) at an IoU above 0.5, as in ImageGrains.

| Architecture | AP | Precision | Recall | D50 |
|---|---|---|---|---|
| Cellpose, U-Net | 0.614 | 0.766 | 0.756 | 4.86 m |
| Cellpose-SAM | 0.610 | 0.703 | 0.822 | 4.94 m |
| Mask R-CNN | 0.628 | 0.741 | 0.804 | 4.70 m |
| the three together | 0.663 | 0.775 | 0.821 | 4.89 m |
{: #table3 }

The model performs weakest on the smaller boulders, which is why both precision and recall improve from 5 m upwards. From 8 m up the model reaches a recall of 0.909 and an AP of 0.769, in the size range that matters most for the analysis ([Table 4](#table4)).

**Table 4.** The final model performance with different size thresholds.

| From | Mapped | Recall | Drawn | Precision | AP |
|---|---|---|---|---|---|
| 3.5 m | 1016 | 0.821 ± 0.028 | 1076 | 0.775 ± 0.029 | 0.663 ± 0.032 |
| 5 m | 461 | 0.874 ± 0.051 | 496 | 0.851 ± 0.059 | 0.753 ± 0.081 |
| 6 m | 266 | 0.872 ± 0.063 | 269 | 0.851 ± 0.071 | 0.758 ± 0.093 |
| 8 m | 99 | 0.909 ± 0.052 | 108 | 0.833 ± 0.079 | 0.769 ± 0.095 |
| 10 m | 39 | 0.923 ± 0.066 | 47 | 0.787 ± 0.146 | 0.735 ± 0.141 |
{: #table4 }

The precision below 5 m is probably better than the measured numbers, because the reference is incomplete at that size. In the three older scenes I checked the output of the networks object by object and marked each one right or wrong instead of drawing every boulder myself, so many small boulders were never drawn in, while most of the small objects the final model drew were correct. So many right detections were counted as false positive ([Figure 7](#Figure7)). For this reason, the figures of the first model are not comparable with the results of the final model on the test pieces.

<figure id="Figure7">
<img src="https://github.com/UP-RS-ESP/up-rs-esp.github.io/raw/master/_posts/Internship_PaulSchrepel_figures/fig07_detections.png">
<figcaption><b>Figure 7.</b> Two tiles of the test pieces, feb at km 66.4 (sharp resolution) and vantor_post at km 18.9 (blurred resolution). Green is a hit, orange an object the networks drew that was not mapped, red a mapped boulder they missed.</figcaption>
</figure>

# 5. Results of the river analysis

## 5.1 The mapped boulders

feb holds the fewest outlines of the five, because it covers the least ground. vantor_post follows, although its checked area is more than four times that of mar and nov. The reason is the flood of August 2026, which swept away or covered most of the previously visible boulders. vantor_pre holds the most outlines and has the highest D50, because it reaches further upstream than the three mapped scenes where the boulders are larger ([Table 5](#table5)).

**Table 5.** The five finished mappings, all outlines from 3.5 m upwards.

| Scene | Outlines | D50 | Largest |
|---|---|---|---|
| mar | 1195 | 4.64 m | 25.7 m |
| nov | 1182 | 4.65 m | 21.9 m |
| feb | 791 | 4.87 m | 21.4 m |
| vantor_pre | 1479 | 5.58 m | 36.3 m |
| vantor_post | 998 | 4.96 m | 30.8 m |
{: #table5 }

## 5.2 Boulder size downstream

Boulder size along the river is analysed in two ways. [Figure 8](#Figure8) shows the percentiles themselves. They are taken in a window of 4 km that moves in steps of 250 m, and a window with fewer than 30 boulders stays empty. [Table 6](#table6) gives one number per scene and percentile. For it the river is cut into sections of 2 km that do not overlap, one percentile is taken per section and a straight line is fitted through those values.

On the 17.5 km that all five scenes cover, no scene declines in any percentile. Whether the boulder size does not change there or the stretch is too short to show it cannot be decided from this. Over the whole river vantor_pre does decline. Its curve is not a steady fall, it is lower at the upper end, reaches its maximum between km 20 and km 26 with a D50 of about 8 m and a D95 of about 30 m, and falls from there to about 4.7 m and 9 m at km 43. Fitted, every percentile of vantor_pre falls and the coarse end falls more than twice as fast as the median ([Table 6](#table6)). vantor_post has the same signs but no significant slope, because fewer boulders are visible, and the image gap leaves it half as many sections. Therefore, its curve stops at km 14, where fewer than 30 boulders fall into a window ([Figure 8](#Figure8)).

<figure id="Figure8">
<img src="https://github.com/UP-RS-ESP/up-rs-esp.github.io/raw/master/_posts/Internship_PaulSchrepel_figures/fig08_fining.png">
<figcaption><b>Figure 8.</b> Percentiles in a 4 km window, stepsize of 250 m. Left the whole river, right only the stretch all five scenes cover.</figcaption>
</figure>

**Table 6.** Downstream trend of the size distribution in metres per river kilometre.

| Scene | D50 | D84 | D90 | D95 | D99 |
|---|---|---|---|---|---|
| vantor_pre | -0.048 | -0.082 | -0.113 | -0.121 | -0.110 |
| vantor_post | -0.030 | -0.060 | -0.102 | -0.130 | -0.155 |
| mar | +0.007 | +0.012 | +0.015 | +0.017 | -0.007 |
| nov | +0.001 | +0.019 | +0.018 | +0.008 | +0.021 |
| feb | +0.068 | +0.112 | +0.147 | +0.258 | +0.134 |
{: #table6 }

## 5.3 The two floods

Whether a boulder in one scene is the same boulder in another is decided geometrically. Two outlines count as one boulder when their centroids are closer than half their mean diameter and their diameters differ by less than a factor of 1.5. Every boulder gets at most one partner, so all permitted pairs are sorted by distance and assigned shortest first, and a boulder that loses its first choice can still take its second. Before anything is compared the two scenes are shifted onto each other with the model of section 3.7. Only ground that both of them checked is compared, and a partner is searched only for boulders above 10 m, while the partner itself can be below 10 m, as long as the two diameters stay within the factor of 1.5.

### 5.3.1 The flood of July 2025

The flood of July 2025 lies between the scene of 3 March 2025 and the scene of 4 November 2025, and the scene of 5 February 2026 follows a winter without a flood. On the 1.42 km² that all three scenes cover, the number of boulders above 10 m is 17, 19 and 20 ([Table 7](#table7)).

**Table 7.** The three mapped scenes on the 1.42 km² they all cover, km 47.8 to 65.2.

|  | mar | nov | feb |
|---|---|---|---|
| boulders | 831 | 715 | 647 |
| above 5 m | 314 | 259 | 290 |
| above 10 m | 17 | 19 | 20 |
{: #table7 }

Of the 17 boulders above 10 m in mar, 14 are found again in nov across the flood, 82 %. From nov to feb, 12 of 19 are found again, 63 % ([Figure 9](#Figure9)). The rate across the flood is therefore not lower than the rate across a season in which nothing happened. The pairs that do match sit 1.5 to 2.0 m apart in the median and at most 5.2 m apart, and none of the three pairs of scenes shows a preferred direction along the river.

I looked at the three boulders of mar that nov does not confirm in the imagery, and no real displacement or removal could be detected. For example, two of them, at km 53.76 and km 54.22, stand in exposed bed in March, while in November the upper one is below the water surface and the lower one lies in shadow, and neither later scene draws an outline above 10 m at either place. In February the upper one is drawn again with 7.3 m ([Figure 10](#Figure10)). The third, at km 52.68, is drawn in March as two stones of 12.4 and 12.1 m side by side and in November as a single outline of 13.4 m, so only one of the two can take the partner. In all three cases the stone is still there and it is the outline that differs. As a counterpart, the two largest boulders of the mapped stretch, at km 53.03, are matched in all three scenes and stand in the same place in each of them, although their diameters also differ between the scenes by up to 4.6 m ([Figure 11](#Figure11)).

<figure id="Figure9">
<img src="https://github.com/UP-RS-ESP/up-rs-esp.github.io/raw/master/_posts/Internship_PaulSchrepel_figures/fig09_matching_2025.png">
<figcaption><b>Figure 9.</b> The three mapped scenes against each other. Left both mappings above 10 m, right the boulders of the first scene, filled where they are found again in the second. The two red rings mark the boulders of Figure 10, the green ring the boulder of Figure 11.</figcaption>
</figure>

<figure id="Figure10">
<img src="https://github.com/UP-RS-ESP/up-rs-esp.github.io/raw/master/_posts/Internship_PaulSchrepel_figures/fig10_boulders_km53_76.jpg">
<figcaption><b>Figure 10.</b> Two boulders of 10.7 and 11.6 m at km 53.76 and km 54.22, ringed in yellow, in the three mapped scenes. The 7.3 m outline that feb holds at the upper place is dotted.</figcaption>
</figure>

<figure id="Figure11">
<img src="https://github.com/UP-RS-ESP/up-rs-esp.github.io/raw/master/_posts/Internship_PaulSchrepel_figures/fig11_boulders_km53_03.jpg">
<figcaption><b>Figure 11.</b> A pair of boulders at km 53.03, the largest objects of all three mapped scenes, in mar, nov and feb.</figcaption>
</figure>

### 5.3.2 The flood of August 2026

The flood of 26 August 2026 lies between the two Vantor scenes. The later scene searches a corridor more than twice as wide, because the river widened, and still holds fewer boulders of every size ([Table 8](#table8)).

On the 4.14 km² that lies in both corridors the two can be compared against each other directly. There vantor_pre holds 1451 boulders and vantor_post 416, 896 above 5 m against 213 and 145 above 10 m against 34, and 582 of the boulders of vantor_post lie outside the older corridor. Of the 145 boulders above 10 m one is found again, and I tested every rigid shift up to 60 m without recovering more.

I also tested whether the two different satellites are the reason for this. feb and vantor_pre come from different sensors, 0.35 against 0.46 m per pixel, and lie up to seven months apart, and between them 22 of the 27 boulders above 10 m are found again, which is the same range as between the three mapped scenes ([Figure 12](#Figure12)).

**Table 8.** The two Vantor mappings, each on its own checked corridor.

|  | vantor_pre | vantor_post |
|---|---|---|
| checked corridor | 4.29 km² | 10.59 km² |
| boulders | 1479 | 998 |
| above 5 m | 920 | 489 |
| above 10 m | 153 | 67 |
{: #table8 }

<figure id="Figure12">
<img src="https://github.com/UP-RS-ESP/up-rs-esp.github.io/raw/master/_posts/Internship_PaulSchrepel_figures/fig12_matching_2026.png">
<figcaption><b>Figure 12.</b> Above feb against vantor_pre, two sensors before the 2026 flood, below vantor_pre against vantor_post. Left both mappings above 10 m, right the boulders of the first scene, filled where they are found again in the second. The green ring marks the boulder of Figure 13, the red ring the boulder of Figure 14.</figcaption>
</figure>

At km 53.03 the boulders of [Figure 11](#Figure11) still stand in vantor_pre, and in vantor_post the river covers the place where they stood ([Figure 13](#Figure13)). The one pair the rule does accept, at km 25.96, is 11.3 m apart and grows from 19.5 to 29.0 m, and in the imagery it is not the same boulder ([Figure 14](#Figure14)).

[Figure 15](#Figure15) shows another example of how much the flood changed the river bed and the boulders in it. None of the boulders above 10 m could be found again.

<figure id="Figure13">
<img src="https://github.com/UP-RS-ESP/up-rs-esp.github.io/raw/master/_posts/Internship_PaulSchrepel_figures/fig13_km53_03_across_2026.jpg">
<figcaption><b>Figure 13.</b> The same place as Figure 11, at km 53.03, in feb, vantor_pre and vantor_post.</figcaption>
</figure>

<figure id="Figure14">
<img src="https://github.com/UP-RS-ESP/up-rs-esp.github.io/raw/master/_posts/Internship_PaulSchrepel_figures/fig14_km25_96_only_pair.jpg">
<figcaption><b>Figure 14.</b> The only pair above 10 m across the 2026 flood, at km 25.96. Each panel carries its own outlines solid and the other scene's dashed.</figcaption>
</figure>

<figure id="Figure15">
<img src="https://github.com/UP-RS-ESP/up-rs-esp.github.io/raw/master/_posts/Internship_PaulSchrepel_figures/fig15_km23_76_rebuilt_bed.jpg">
<figcaption><b>Figure 15.</b> 410 m of valley at km 23.76 with four boulders above 10 m before the flood, none of them afterwards, and six new ones of 10.6 to 18.6 m on the debris sheet. Each panel carries its own outlines solid and the other scene's dashed.</figcaption>
</figure>

# 6. Discussion

## 6.1 The detection model

How well the detection works depends not only on the pixel size but also on the sharpness of the imagery. In the hand check of the first model the recall falls from 0.93 to 0.40 above km 47.5, along the blurred upper half of vantor_pre, although the pixel size is the same. The larger boulders, which are more important for such an analysis, are still drawn reliably: over all sizes the final model reaches an AP of 0.663, from 5 m upwards 0.753 with a recall of 0.874 at a precision of 0.851, and from 8 m upwards 0.769 with a recall of 0.909 at a precision of 0.833 (section 4). It also draws them at the right size, with a D50 of 4.89 m against 4.82 m in the hand mapping and a D84 of 6.90 m against 7.02 m. The model is therefore able to do most of the mapping autonomously, but its output still must be checked by hand, and it should be applied only to imagery that is not coarser or blurrier than the imagery used here, 0.33 to 0.47 m per pixel.

## 6.2 Boulder size downstream

Boulder size is expected to decrease downstream, through abrasion and through sorting, which carries the finer material further (Rice, 1998). On the 17.5 km that all five scenes cover no scene declines in any percentile (section 5.2). Whether the boulder size does not change there or the stretch is too short to show a change cannot be decided from these five scenes.

The two Vantor mappings reach much further, and over their length the picture is clearer. Boulder size rises over the first 20 km, reaches its maximum between km 20 and km 26 and falls from there to about km 43, significantly in every percentile of vantor_pre and more than twice as fast at D95 as at the median (section 5.2).

The decline ends in the same two kilometres in which the valley flattens. Between km 40 and km 45 the river still falls 23.6 m per kilometre, between km 45 and km 50 only 12.9 (section 2), and from about km 45 the percentiles stay level. A flatter river carries less, so the sorting that makes the boulders smaller downstream weakens where the gradient drops, which could be one of the reasons the decline stops there. Two named tributaries join the river in the same place as well, the Salankhu Khola at km 45.1 and the Phalankhu at km 46.3 (OpenStreetMap contributors, 2026), and if they bring in material of their own they mix up the grain size again at their junction and a new section of the river begins below them (Rice, 1998).

Even more imagery would be needed to prove these observations and to say whether the fining of the large boulders really takes place here. Nevertheless, a trend can already be seen in both of the Vantor scenes.

## 6.3 The two floods and the boulder movement

Huber et al. (2020) worked on this river, on two boulder fields that lie at km 46 of this mapping and some 15 km further down near Devighat. For boulders of 8.5 to 18.6 m they derive the discharge at which a boulder of that size begins to move, 3.6·10³ to 2.0·10⁵ m³/s, from three different relations. The two floods of this report can be compared with these numbers.

The flood of July 2025 stays well below it. The Flood Forecasting Division read the gauge at Betrawati, which lies inside the stretch that mar, nov and feb cover, where the level rose from 1.60 m to 4.18 m at 05:50, about 220 to about 1600 m³/s on their rating curve (myRepublica, 2025). That peak is less than half the lowest discharge Huber et al. put on the smallest of their boulders, so on their numbers the flood could not move a boulder of ten metres in this stretch, and the analysis in this report say the same. None of the large boulders had moved, neither in the comparison nor in the imagery itself.

The flood of August 2026 is the opposite. No gauge in the valley survived it. Chand et al. (2026) modelled the flood with 121 million m³ of water and get a peak of 23000 m³/s at Syabrubesi, which is km 15.8 of this mapping and 6 to 9 km upstream of the places in section 5.3.2, inside the range Huber et al. require and about fifteen times the measured peak of 2025. The mapping and the imagery show a river bed that has been completely rebuilt. 582 boulders lie outside the corridor the older scene covers, and of the 145 above 10 m on ground that both scenes checked only one finds a partner, which in the imagery turns out to be a different boulder. Not one of the large boulders of vantor_pre can be found again after the flood (section 5.3.2).

Movement itself cannot be measured in either flood. In 2025 nothing moved, in 2026 nothing can be recognised again. The mapping also cannot say where the boulders of 2026 went. An orthophoto shows only what lies above the water, so a boulder could be below the water level that is still high in vantor_post, or it can have been carried far downstream or broken up, and telling these apart was not possible in this analysis.

## 6.4 Limits of the analysis

The resolution of the imagery decides whether an analysis like this is possible at all and from which size on a boulder can be included. Small boulders cover only a few pixels and were the hardest to detect, so the thresholds here are 5 m for the size distribution and 10 m for the two floods.

The water level also affects how large a boulder is measured. Only the part that rises above the water surface is visible, so the same stone comes out smaller when the river stands higher, and when it is submerged it does not appear in the mapping at all. The upper of the two boulders in [Figure 10](#Figure10) shows both, 10.7 m in March, nothing in November and 7.3 m in February.

Finally, the mapping itself brings errors with it. Not every object can be called a boulder with certainty, part of a shadow sometimes ends up inside an outline, and the same stone is not drawn twice in exactly the same way. The imagery is part of this problem because the upper reaches are blurred, single stretches lie under cloud and are left out of the checked ground, and the scenes do not lie exactly on top of each other, even after correction. This is why I did not take the statistical result completely on its own and checked every boulder that lost its partner again in the imagery.

# 7. Conclusions

Most of the work went into making the five scenes comparable at all. They come from different sensors at 0.33 to 0.47 m per pixel, they cover different lengths of the river, one of them has a gap of 16 km, and they do not lie exactly on top of each other, so a common kilometer range, a cloud mask for every scene and an offset model between them had to be built before two mappings could be held against each other. The hand mapping of the first three scenes took the largest part of the time, I had to draw three thousand outlines one by one.

I therefore tried to build a model that could do the same job faster on the two Vantor scenes, which were delivered later in the internship. As the results show, it worked well, and it took over most of the hand mapping. It draws the larger boulders reliably and at the right size, it mapped 68 km of new imagery in a few hours on its own instead of days of hand work, and it can be used on further scenes as long as the imagery is comparable to the one it was trained on.

The boulders become smaller downstream, significantly in every percentile of vantor_pre, but only the two Vantor scenes are long enough to show it. The trend is therefore visible but cannot be confirmed from this amount of data. No moved boulder could be tracked in either flood, in 2025 because nothing happened above 10 m and in 2026 because nothing can be recognised again.

Both would need more data. A scene taken longer after the flood of August 2026, with a lower water level, would show whether the biggest boulders are only covered or really gone, and repeating the comparison from 8 m upwards instead of 10 m would bring several times as many boulders into it. The fining could be followed the same way, over more scenes and a longer reach. It would also be interesting to see how the detection model holds up on a river it was not trained on. If it does, the next analysis of this valley or another one can be done much faster and more easily than this one.

# References

Chan, V., Rheinwalt, A. and Bookhagen, B. (2026): OrthoSAM: multi-scale extension of the Segment Anything Model for river pebble delineation from large orthophotos. Earth Surface Dynamics 14, 391-416.

Chand, M. B., Kayastha, R. B., Adhikari, S., Pokharel, A., Moktan, B., Bajracharya, H., Basnet, U. and Paudel, P. K. (2026): Rapid situation report, Bhotekoshi-Trishuli catastrophe. Youth Alliance for Environment, Kathmandu, 31 August 2026.

CLaSH, Center for Land Surface Hazards (2026): August 2026 Nepal Trishuli Flood. StoryMap, last updated 19 October 2026, storymaps.arcgis.com/stories/f2b2425eac544929a7d18f4c90b41d66

ekantipur (2025): Severe flood in Bhotekoshi: Miteri bridge of Rasuwagadhi crossing washed away, 8 July 2025.

ESA (2024): Copernicus DEM GLO-30, global digital surface model at 30 m, read from the open data archive on 18 November 2026.

He, K., Gkioxari, G., Dollar, P. and Girshick, R. (2017): Mask R-CNN. IEEE International Conference on Computer Vision.

Huber, M. L., Lupker, M., Gallen, S. F., Christl, M. and Gajurel, A. P. (2020): Timing of exotic, far-traveled boulder emplacement and paleo-outburst flooding in the central Himalayas. Earth Surface Dynamics 8, 769-787.

Mair, D., Witz, G., Do Prado, A., Garefalakis, P., Wild, A., Ville, F., Schuster, B., Horn, M., Österle, J., Fabbri, S. C., Litty, C., Achleitner, S., Leistner, S., Hiller, C. and Schlunegger, F. (2026): ImageGrains 2.0, improved precision and generalization for grain segmentation. Earth Surface Dynamics 14, 527-551, doi:10.5194/esurf-14-527-2026.

myRepublica (2025): Bhote Koshi wreaked havoc without heavy rain, what caused the flood? 8 July 2025, gauge readings of the Flood Forecasting Division, Department of Hydrology and Meteorology.

OpenStreetMap contributors (2026): Boundaries and place coordinates for the study area map, queried 17 November 2026, and named watercourses along the corridor, queried through the Overpass API on 3 December 2026.

Pachitariu, M., Rariden, M. and Stringer, C. (2025): Cellpose-SAM, superhuman generalization for cellular segmentation. bioRxiv, doi:10.1101/2025.04.28.651001.

Rice, S. (1998): Which tributaries disrupt downstream fining along gravel-bed rivers? Geomorphology 22, 39-56.

Shobe, C. M., Turowski, J. M., Nativ, R., Glade, R. C., Bennett, G. L. and Dini, B. (2021): The role of infrequently mobile boulders in modulating landscape evolution and geomorphic hazards. Earth-Science Reviews 220, 103717.

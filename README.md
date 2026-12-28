<div align="center">

<h1>Repurposing LiDAR Depth Completion<br>via Geometry-Guided Radar Refinement</h1>

<p>
<b>Jin-Yong Kim</b><sup>1</sup> &nbsp;&nbsp;
<b>Dong-Hee Paek</b><sup>2</sup> &nbsp;&nbsp;
<b>Jin-Hwi Park</b><sup>1,*</sup>
</p>

<p>
<sup>1</sup> Graduate School of Advanced Imaging Science, Multimedia and Film (GSAIM), Chung-Ang University<br>
<sup>2</sup> Department of Mobility Science and Engineering, Korea University<br>
<sub><sup>*</sup> Corresponding author</sub>
</p>

<p>
<a href="https://jiny0ngkim.github.io/Repurposing-LiDAR-Depth-Completion-via-Geometry-Guided-Radar-Refinement/"><img src="https://img.shields.io/badge/Project-Page-0068B7?style=flat-square&logo=githubpages&logoColor=white" alt="Project page"></a>
<a href="https://jiny0ngkim.github.io/Repurposing-LiDAR-Depth-Completion-via-Geometry-Guided-Radar-Refinement/#overview"><img src="https://img.shields.io/badge/Demo-Video-7030A0?style=flat-square" alt="Demo video"></a>
<a href="https://www.nuscenes.org/"><img src="https://img.shields.io/badge/3D_radar-nuScenes-0B7A3E?style=flat-square" alt="nuScenes, 3D radar"></a>
<a href="https://github.com/kaist-avelab/K-Radar"><img src="https://img.shields.io/badge/4D_radar-K--Radar-0B7A3E?style=flat-square" alt="K-Radar, 4D radar"></a>
</p>

<a href="https://jiny0ngkim.github.io/Repurposing-LiDAR-Depth-Completion-via-Geometry-Guided-Radar-Refinement/"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/static/img/method_dark.webp"><img src="docs/static/img/method.webp" width="720" alt="Radar returns move to the pixels where monocular depth matches their range, and returns that fit nothing are marked"></picture></a>

</div>

## 📡 Overview

LiDAR depth completion models fail on radar because radar returns are sparse, noisy, and often misplaced in the image. Instead of designing another radar-specific network, we refine the radar input so that existing LiDAR models can use it as it is.

- 🧩 **Training-free refinement.** The two stages have no learnable parameters.
- 🔌 **Works with released models.** Zero-shot and test-time adaptive LiDAR models run on radar without retraining.
- 📉 **65% lower MAE on average** across four models and two datasets, and at least 36% lower in every case.
- 🏆 **Lowest error in the supervised setting** among the compared methods on both nuScenes and K-Radar.

## 🧭 Method

<p align="center"><img src="docs/static/img/overview.webp" width="100%" alt="Overview of the proposed framework"></p>

| | Stage | What it does |
|:---:|:---|:---|
| 🎯 | **Boundary-aware angular refinement** | Moves each return to the pixel in its image column whose monocular depth best matches the measured range, away from depth boundaries |
| 🧹 | **Geometry-consistent noise rejection** | Removes returns that contradict their locally planar neighbourhood or the depth ordering of the road |

The measured range of a return is never changed.

<p align="center"><img src="docs/static/img/refine_vis.webp" width="100%" alt="Raw radar, refined radar, and refined radar over LiDAR"></p>
<p align="center"><sub>Raw radar, refined radar, and refined radar over LiDAR on nuScenes (top) and K-Radar (bottom)</sub></p>

## 📊 Results

All errors are in millimetres at a maximum range of 80 m. Lower is better.

**🔌 LiDAR models on radar, without retraining (MAE)**

| Model | Type | nuScenes<br>raw → refined | Change | K-Radar<br>raw → refined | Change |
|:---|:---|:---:|:---:|:---:|:---:|
| Prior-Depth-Anything | Zero-shot | 12291.2&nbsp;→&nbsp;**5417.3** | −56% | 29000.0&nbsp;→&nbsp;**4277.6** | −85% |
| OMNI-DC | Zero-shot | 7798.1&nbsp;→&nbsp;**3087.2** | −60% | 21160.5&nbsp;→&nbsp;**5596.7** | −74% |
| Marigold-DC | TTA | 16171.0&nbsp;→&nbsp;**10242.1** | −37% | 25765.9&nbsp;→&nbsp;**11030.1** | −57% |
| TestPrompt-DC | TTA | 18564.5&nbsp;→&nbsp;**4999.6** | −73% | 27728.9&nbsp;→&nbsp;**6852.5** | −75% |

<sub>TTA: test-time adaptation</sub>

**🏆 Comparison with radar-specific methods (supervised)**

<table>
<thead>
<tr><th rowspan="2" align="left">Method</th><th colspan="2" align="center">nuScenes</th><th colspan="2" align="center">K-Radar</th></tr>
<tr><th align="center">MAE</th><th align="center">RMSE</th><th align="center">MAE</th><th align="center">RMSE</th></tr>
</thead>
<tbody>
<tr><td align="left">RadarNet</td><td align="center">2179.3</td><td align="center">4898.7</td><td align="center">3933.4</td><td align="center">7946.1</td></tr>
<tr><td align="left">Sparse-Beats-Dense</td><td align="center">1927.0</td><td align="center">4609.6</td><td align="center">4007.9</td><td align="center">7308.8</td></tr>
<tr><td align="left">RadarCam-Depth</td><td align="center">1689.7</td><td align="center">3948.0</td><td align="center">3724.4</td><td align="center">7226.0</td></tr>
<tr><td align="left">GET-UP</td><td align="center">1632.0</td><td align="center">3932.0</td><td align="center">3739.0</td><td align="center">7274.1</td></tr>
<tr><td align="left">TacoDepth</td><td align="center">1492.4</td><td align="center">3324.8</td><td align="center">–</td><td align="center">–</td></tr>
<tr><td align="left">POLAR</td><td align="center">1407.8</td><td align="center">3193.5</td><td align="center">–</td><td align="center">–</td></tr>
<tr><td align="left"><b>Ours</b></td><td align="center"><b>540.2</b></td><td align="center"><b>1988.4</b></td><td align="center"><b>3176.9</b></td><td align="center"><b>6554.3</b></td></tr>
</tbody>
</table>

More results and an interactive comparison are on the [project page](https://jiny0ngkim.github.io/Repurposing-LiDAR-Depth-Completion-via-Geometry-Guided-Radar-Refinement/).

## 📝 Citation

BibTeX will be added soon.

## 🙏 Acknowledgements

Images and video are made from [nuScenes](https://www.nuscenes.org/) and [K-Radar](https://github.com/kaist-avelab/K-Radar) and remain under the licences of those datasets.

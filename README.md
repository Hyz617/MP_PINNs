<div align="center">

<h1>MP-PINN</h1>
<h3>Multi-Plane Decomposed Physics-Informed Neural Networks</h3>
<p><strong>Learnable planes. Analytical derivatives. Flow reconstruction across scales.</strong></p>

<p>
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&amp;logo=pytorch&amp;logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/Triton-C%C2%B2--Jet-0F766E?style=flat-square" alt="Triton C²-Jet">
  <a href="#reproduce-in-google-colab"><img src="https://img.shields.io/badge/Google_Colab-Coming_Soon-F9AB00?style=flat-square&amp;logo=googlecolab&amp;logoColor=white" alt="Google Colab"></a>
  <img src="https://img.shields.io/badge/License-MIT-2563EB?style=flat-square" alt="MIT License">
</p>

<p>Official repository of <strong>MP-PINN</strong>, featuring analytical <strong>C²-Jet cubic B-spline operators in PyTorch and Triton</strong>.</p>
<p><sub>Yuanzhe He, Shijie Xu, Yutao Zheng, Ning Liu, and Weiwei Cai* · School of Mechanical Engineering, Shanghai Jiao Tong University</sub></p>

<p>
  <a href="#flow-showcase">Flow showcase</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#reproduce-in-google-colab">Colab reproduction</a> ·
  <a href="#datasets-and-checkpoints">Datasets &amp; checkpoints</a>
</p>

</div>

> **Release Notice:** Code and reproduction scripts will be released upon arXiv preprint / paper acceptance.

---

## Flow showcase

From a Kármán vortex street to three-dimensional turbulence: four views of the reconstruction cases. GIF previews play inline; open the MP4 links for HD playback.

<table>
  <tr>
    <td align="center" valign="top" width="50%">
      <h3>Case 1 · Isothermal Cylinder Wake</h3>
      <img src="assets/demos/case1_cylinder_wake.gif" width="100%" alt="Case 1 animation: isothermal cylinder wake and Kármán vortex street at Re=100">
      <p><strong>Re = 100</strong><br>Kármán vortex street</p>
      <p><a href="assets/demos/case1_cylinder_wake.mp4">Watch HD MP4</a></p>
    </td>
    <td align="center" valign="top" width="50%">
      <h3>Case 2 · Heated Cylinder Coupled Wake</h3>
      <img src="assets/demos/case2_thermal_wake.gif" width="100%" alt="Case 2 animation: coupled velocity, pressure, and temperature in a heated cylinder wake">
      <p><strong>Re<sub>D</sub> = 353 ± 37 · Pr<sub>eff</sub> = 0.388 ± 0.024</strong><br>Coupled <code>u, v, p, T</code></p>
      <p><a href="assets/demos/case2_thermal_wake.mp4">Watch HD MP4</a></p>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%">
      <h3>Case 3 · 2D Multi-Scale Decaying Turbulence</h3>
      <img src="assets/demos/case3_2d_turbulence.gif" width="100%" alt="Case 3 animation: multiscale vorticity in two-dimensional decaying turbulence at Re=1000">
      <p><strong>Re = 1000</strong><br>Mean vorticity correlation: <code>r(ω_z) = 0.9151</code></p>
      <p><a href="assets/demos/case3_2d_turbulence.mp4">Watch HD MP4</a></p>
    </td>
    <td align="center" valign="top" width="50%">
      <h3>Case 4 · 3D JHTDB Isotropic Turbulence</h3>
      <img src="assets/demos/case4_3d_turbulence.gif" width="100%" alt="Case 4 animation: three-dimensional JHTDB turbulence vortex tubes at Q=82.165 with 1.0% sparse sampling">
      <p><strong>1.0% sparse sampling · Q = 82.165 vortex tubes</strong><br><code>k = 10–48</code> spectral RMSE: <strong>2.66 vs 2.94</strong></p>
      <p><a href="assets/demos/case4_3d_turbulence.mp4">Watch HD MP4</a></p>
    </td>
  </tr>
</table>

## Architecture

<p align="center">
  <a href="assets/figures/fig1_architecture.png"><img src="assets/figures/fig1_architecture.png" width="100%" alt="MP-PINN three-panel architecture: unified five-step C² backbone, analytical QRes C²-Jet and SO(C) mechanisms, and task-matched Classes I-III"></a>
</p>

---

## Reproduce in Google Colab

Code, the Google Colab reproduction notebook (`Run_MP_PINN_JCP_Colab.ipynb`), PyTorch/Triton C²-Jet implementations, and verification suites will be released here upon arXiv preprint / paper acceptance.

## Datasets and checkpoints

Prepared datasets, seed-42 checkpoints, reference predictions, and timing scripts for Cases 1–5 will be published alongside the code release under the [MIT License](LICENSE).

## Contact

For inquiries regarding the manuscript or upcoming code release, please contact the corresponding author: **Weiwei Cai** (`cweiwei@sjtu.edu.cn`).

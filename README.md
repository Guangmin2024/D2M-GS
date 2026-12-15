<h1 align="center">D²M-GS</h1>
<h3 align="center">Diffusion-Driven Few-to-Multiple Gaussian Splatting</h3>

<p align="center">
  Guangmin Gao, Guilong Zhang, Wenyu Chen, Shuxun Liu, Pengfei Liu, Huaici Zhao, Ronghua Zhang
</p>
<p align="center">
  Accepted by <b>IEEE Transactions on Visualization and Computer Graphics (TVCG)</b>
</p>
<p align="center"><b>English</b> · <a href="README_CN.md">简体中文</a></p>

<p align="center">
  <a href="#abstract">Abstract</a> · <a href="#pipeline">Pipeline</a> · <a href="#qualitative-results">Results</a> · <a href="#quick-start">Quick start</a> · <a href="#citation">Citation</a>
</p>

<p align="center">
  <a href="assets/overview.png"><img src="assets/overview.png" width="500" alt="Sparse input views and a reconstruction of the Bicycle scene. The lower panel compares 3DGS and FSGS on the left with D²M-GS on the right."></a>
</p>

## Abstract

Synthesizing novel views from limited observations remains a challenging problem in computer vision. Although 3D Gaussian Splatting (3DGS) enables real-time rendering, its optimization often suffers from geometric collapse and texture degradation under sparse-view settings. To address this problem, we propose Diffusion-Driven Few-to-Multiple Gaussian Splatting (D²M-GS), a sparse-view reconstruction framework that combines geometric anchoring with restoration-based texture refinement.

To handle the scale and shift ambiguity of monocular depth priors, we introduce a dual-domain affine-invariant structural constraint, which uses monocular depth predictions as relative structural priors and regularizes the rendered geometry in both the depth and disparity domains rather than fitting unreliable absolute depth values. To improve appearance in weakly observed regions, we further propose Manifold Restoration Stochastic Differential Equations (MR-SDE). Treating coarse renderings as degraded observations, MR-SDE uses conditional restoration priors to recover plausible texture details while promoting geometric compatibility across pseudo-views and reducing the risk of generative content drift.

Extensive evaluations on the LLFF, Mip-NeRF 360, and Blender datasets show that D²M-GS consistently improves sparse-view reconstruction quality over standard 3DGS and recent sparse-view baselines while retaining real-time rendering efficiency.

## Pipeline

[![D²M-GS pipeline showing sparse input views, Gaussian initialization, geometric constraints in depth and disparity space, and MR-SDE texture recovery](assets/pipeline.png)](assets/pipeline.png)

We initialize 3D Gaussians with COLMAP. During optimization, the observed views and monocular depth priors constrain scene geometry. MR-SDE restores coarse renderings from virtual cameras and supplies additional texture supervision. The optimized Gaussians render directly at inference time.

## Qualitative results

The first three figures show, from left to right, ground truth, 3DGS, Mip-Splatting, FSGS, and **D²M-GS (Ours)**. Click any figure to view it at full resolution.

### LLFF

[![LLFF comparison on Fern, Flower, Horns, and Trex with magnified regions highlighting leaves, petals, and fine structures](assets/llff.png)](assets/llff.png)

### Mip-NeRF 360

[![Mip-NeRF 360 comparison on Counter, Kitchen, and Room with close-ups of objects and edges](assets/mipnerf360.png)](assets/mipnerf360.png)

### Blender

[![Blender comparison on Ficus, Hotdog, and Lego with details of foliage, the plate, and the excavator](assets/blender.png)](assets/blender.png)

### DTU geometry

[![Point cloud comparison from two viewpoints on DTU. The columns show ground truth, FSGS, and D²M-GS.](assets/dtu.png)](assets/dtu.png)

### MR-SDE restoration

[![Three neighboring virtual views before and after MR-SDE restoration, with close-ups of a rooftop](assets/mrsde.png)](assets/mrsde.png)

Each column follows the same rooftop from a different viewpoint. The top row shows the coarse renderings and the bottom row shows the restored pseudo-views.

## Installation

Use an NVIDIA GPU with CUDA Toolkit 11.8 and a compatible C++ compiler.

```bash
cd ddmgs
conda create -n d2mgs python=3.10 -y
conda activate d2mgs
pip install torch==2.6.0 torchvision==0.21.0 --index-url https://download.pytorch.org/whl/cu118
pip install numpy==1.26.4 scipy plyfile open3d opencv-python==4.11.0.86 timm torchmetrics matplotlib imageio tqdm ninja
pip install --no-build-isolation ./submodules/diff-gaussian-rasterization-confidence ./submodules/simple-knn
```

## Data preparation

Download [LLFF](https://github.com/bmild/nerf#running-code) or [Mip-NeRF 360](https://jonbarron.info/mipnerf360/). Follow the [FSGS guide](https://github.com/VITA-Group/FSGS#data-preparation) to prepare the initial point clouds.

For the three-view Fern example, place `images_8/`, `sparse/0/`, `poses_bounds.npy`, and `3_views/dense/fused.ply` under `data/llff/fern/`.

## Quick start

The example below trains the depth-supervised model on Fern, renders the test views, and evaluates image quality. It runs without MR-SDE.

```bash
# Train
python train.py -s data/llff/fern -i images_8 -m output/fern --eval --n_views 3 --sample_pseudo_interval 1 --iterations 10000

# Render
python render.py -s data/llff/fern -m output/fern --iteration 10000 --skip_train

# Evaluate
python metrics.py -s data/llff/fern -m output/fern
```

Find the rendered images in `output/fern/test/ours_10000/renders/` and the PSNR, SSIM, and LPIPS scores in `output/fern/results.json`.

## Citation

If you use D²M-GS in your research, please cite our paper.

```bibtex
@article{gao_d2mgs,
  title   = {{D$^{2}$M-GS}: Diffusion-Driven Few-to-Multiple Gaussian Splatting},
  author  = {Gao, Guangmin and Zhang, Guilong and Chen, Wenyu and Liu, Shuxun and
             Liu, Pengfei and Zhao, Huaici and Zhang, Ronghua},
  journal = {IEEE Transactions on Visualization and Computer Graphics},
  note    = {Accepted for publication}
}
```

## Acknowledgments

We thank the authors of [3DGS](https://github.com/graphdeco-inria/gaussian-splatting), [FSGS](https://github.com/VITA-Group/FSGS), [MiDaS](https://github.com/isl-org/MiDaS), and [IR-SDE](https://github.com/Algolzw/image-restoration-sde) for sharing their code.

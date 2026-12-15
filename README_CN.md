<h1 align="center">D²M-GS</h1>
<h3 align="center">Diffusion-Driven Few-to-Multiple Gaussian Splatting</h3>

<p align="center">
  Guangmin Gao, Guilong Zhang, Wenyu Chen, Shuxun Liu, Pengfei Liu, Huaici Zhao, Ronghua Zhang
</p>
<p align="center">
  已被 <b>IEEE Transactions on Visualization and Computer Graphics (TVCG)</b> 接收
</p>
<p align="center"><a href="README.md">English</a> · <b>简体中文</b></p>

<p align="center">
  <a href="#摘要">摘要</a> · <a href="#方法流程">方法流程</a> · <a href="#实验效果">实验效果</a> · <a href="#快速开始">快速开始</a> · <a href="#论文引用">论文引用</a>
</p>

<p align="center">
  <a href="assets/overview.png"><img src="assets/overview.png" width="500" alt="Bicycle 场景的稀疏输入视图与三维重建结果。下半部分左侧为 3DGS 和 FSGS，右侧为 D²M-GS。"></a>
</p>

## 摘要

仅凭少量观测合成新视角图像，仍是计算机视觉中的一项挑战。尽管 3D Gaussian Splatting（3DGS）能够实现实时渲染，但在稀疏视角下，优化过程中容易出现几何坍塌和纹理退化。为此，我们提出了 Diffusion-Driven Few-to-Multiple Gaussian Splatting（D²M-GS），一种将几何锚定与基于图像恢复的纹理细化相结合的稀疏视角重建框架。

针对单目深度先验中的尺度与偏移歧义，我们提出双域仿射不变结构约束。该约束利用单目深度预测提供的相对结构信息，在深度域和视差域共同约束渲染几何，从而降低对绝对深度值准确性的依赖。为改善观测不足区域的外观，我们进一步提出流形恢复随机微分方程（MR-SDE）。MR-SDE 将粗渲染图像视为退化观测，借助条件恢复先验重建合理的纹理细节，同时促进不同伪视图之间的几何一致性，降低生成内容漂移的风险。

在 LLFF、Mip-NeRF 360 和 Blender 数据集上的大量实验表明，与标准 3DGS 和近期的稀疏视角基线方法相比，D²M-GS 在保持实时渲染效率的同时，稳定提升了稀疏视角重建质量。

## 方法流程

[![D²M-GS 方法流程，涵盖稀疏视图输入、高斯初始化、深度与视差双域几何约束及 MR-SDE 纹理恢复](assets/pipeline.png)](assets/pipeline.png)

我们通过 COLMAP 初始化三维高斯。优化时，真实视图和单目深度先验共同约束场景几何。MR-SDE 对虚拟相机下的粗渲染图像进行恢复，为训练提供额外的纹理监督。推理时可直接使用优化后的三维高斯进行渲染。

## 实验效果

前三组对比图从左到右依次为真实图像（GT）、3DGS、Mip-Splatting、FSGS 和 **D²M-GS（Ours）**。点击任意图片可查看大图。

### LLFF

[![LLFF 数据集上 Fern、Flower、Horns 和 Trex 场景的渲染对比，局部放大展示叶片、花瓣和细小结构](assets/llff.png)](assets/llff.png)

### Mip-NeRF 360

[![Mip-NeRF 360 数据集上 Counter、Kitchen 和 Room 场景的渲染对比，局部放大展示物体与边缘细节](assets/mipnerf360.png)](assets/mipnerf360.png)

### Blender

[![Blender 数据集上 Ficus、Hotdog 和 Lego 场景的渲染对比，局部放大展示树叶、餐盘和挖掘机细节](assets/blender.png)](assets/blender.png)

### DTU 几何重建

[![DTU 数据集上两个视角的点云对比，从左到右依次为真实点云、FSGS 和 D²M-GS](assets/dtu.png)](assets/dtu.png)

### MR-SDE 伪视图恢复

[![三个相邻虚拟视角下 MR-SDE 恢复前后的效果，局部放大展示屋顶细节](assets/mrsde.png)](assets/mrsde.png)

三列展示了相邻视角下的同一处屋顶。上排为粗渲染图像，下排为经 MR-SDE 恢复的伪视图。

## 环境安装

请准备 NVIDIA 显卡、CUDA Toolkit 11.8 和兼容的 C++ 编译器。

```bash
cd ddmgs
conda create -n d2mgs python=3.10 -y
conda activate d2mgs
pip install torch==2.6.0 torchvision==0.21.0 --index-url https://download.pytorch.org/whl/cu118
pip install numpy==1.26.4 scipy plyfile open3d opencv-python==4.11.0.86 timm torchmetrics matplotlib imageio tqdm ninja
pip install --no-build-isolation ./submodules/diff-gaussian-rasterization-confidence ./submodules/simple-knn
```

## 数据准备

下载 [LLFF](https://github.com/bmild/nerf#running-code) 或 [Mip-NeRF 360](https://jonbarron.info/mipnerf360/) 数据集，参考 [FSGS 数据预处理说明](https://github.com/VITA-Group/FSGS#data-preparation) 准备初始点云。

以 Fern 场景的三视角训练为例，请将 `images_8/`、`sparse/0/`、`poses_bounds.npy` 和 `3_views/dense/fused.ply` 放在 `data/llff/fern/` 目录下。

## 快速开始

下面的示例在 Fern 场景上进行深度监督训练，随后渲染测试视角并评估图像质量。该示例未启用 MR-SDE。

```bash
# 训练
python train.py -s data/llff/fern -i images_8 -m output/fern --eval --n_views 3 --sample_pseudo_interval 1 --iterations 10000

# 渲染
python render.py -s data/llff/fern -m output/fern --iteration 10000 --skip_train

# 评估
python metrics.py -s data/llff/fern -m output/fern
```

渲染图像保存在 `output/fern/test/ours_10000/renders/`，PSNR、SSIM 和 LPIPS 指标保存在 `output/fern/results.json`。

## 论文引用

如果 D²M-GS 对你的研究有帮助，欢迎引用我们的论文。

```bibtex
@article{gao_d2mgs,
  title   = {{D$^{2}$M-GS}: Diffusion-Driven Few-to-Multiple Gaussian Splatting},
  author  = {Gao, Guangmin and Zhang, Guilong and Chen, Wenyu and Liu, Shuxun and
             Liu, Pengfei and Zhao, Huaici and Zhang, Ronghua},
  journal = {IEEE Transactions on Visualization and Computer Graphics},
  note    = {Accepted for publication}
}
```

## 致谢

感谢 [3DGS](https://github.com/graphdeco-inria/gaussian-splatting)、[FSGS](https://github.com/VITA-Group/FSGS)、[MiDaS](https://github.com/isl-org/MiDaS) 和 [IR-SDE](https://github.com/Algolzw/image-restoration-sde) 的作者分享代码。

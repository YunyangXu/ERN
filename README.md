# ERN: An Edge Reconstruction Network for Image Super-Resolution Diffusion Model

> Official implementation of the paper  
> **"ERN: An Edge Reconstruction Network for Image Super-Resolution Diffusion Model"**  
> *(Currently under review)*

---

## 📄 Overview
This repository contains the placeholder for the official implementation of **ERN**,  
a novel **Edge Reconstruction Network** designed to enhance the structural fidelity  
of diffusion-based image super-resolution models.

ERN introduces an explicit **edge reconstruction module** that predicts high-resolution edges  
and integrates them via a **Guided Reconstruction Network (GRN)**, effectively improving both  
reconstruction accuracy and perceptual realism.

---

## 🧠 Method (Conceptual Illustration)
<p align="center">
  <img src="assets/ern_framework.png" width="80%">
</p>

- **ERN:** reconstructs structural edges from low-resolution inputs.  
- **GRN:** fuses edge priors into the diffusion process to guide detail generation.  
- **Result:** sharper boundaries, more realistic textures, and consistent geometric structure.

---

## 🧪 Experimental Setting
ERN is evaluated on four widely used benchmarks:
- **ImageNet-Test**
- **DIV2K**
- **RealSR**
- **RealSet65**

**Metrics:** PSNR, SSIM, FID, and NIQE.

---

## ⚙️ Current Status
- 🔄 Paper **under review**.  
- 🧩 The full codebase, pretrained models, and scripts **will be released** upon acceptance.  
- 📅 Expected release: *after the camera-ready submission.*

---

## 💡 Citation
If you wish to reference this work, please cite it as:

```bibtex
@misc{xu2025ern,
  title   = {ERN: An Edge Reconstruction Network for Image Super-Resolution Diffusion Model},
  author  = {Xu, Yunyang and et al.},
  year    = {2025},
  note    = {Under review}
}

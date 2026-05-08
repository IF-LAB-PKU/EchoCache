# EchoCache: Audio-Driven Adaptive Caching for Accelerating Video Diffusion Transformers

<div align="center">

<p>
<a href='[TODO: arXiv Link]'><img src='https://img.shields.io/badge/Paper-arXiv-red'></a>
<a href='[TODO: Project Page Link]'><img src='https://img.shields.io/badge/Project-Page-blue'></a>
<a href='https://github.com/[TODO: Username]/EchoCache'><img src='https://img.shields.io/github/stars/[TODO: Username]/EchoCache?style=social'></a>
</p>

[TODO: Insert a Teaser GIF or Model Architecture Image here]
<i>EchoCache dynamically adjusts the refresh rate of DiT latents based on audio saliency anchors, achieving significant acceleration without compromising lip-sync quality.</i>
</div>

---

## 🔥 News
* `2025/05/XX` 🚀 **EchoCache** v1.0 code and Appendix experiments are officially released!
* `2025/04/XX` ✨ Support for **Wan2.2-S2V** and **HunyuanVideo** is now integrated.
* `2025/03/XX` 📄 Our paper is available on arXiv.

## 💡 Overview
**EchoCache** is an audio-driven adaptive caching mechanism designed for Video Diffusion Transformers (DiT). Unlike uniform caching methods, EchoCache leverages **Cross-modal Saliency Anchors** to sense the energy fluctuations in audio signals. 

**Key Features:**
- **Dynamic Refreshing:** Automatically allocates more computation to high-energy audio segments (e.g., explosive sounds, rapid speech) and reuses features during silence or steady segments.
- **Adaptive Quantization:** A novel residual quantization manager that minimizes memory overhead while maintaining high fidelity.
- **Plug-and-Play:** Seamlessly integrates with SOTA models like Wan2.2, CogVideoX, and HunyuanVideo without re-training.

## 🛠️ Installation

### 1. Environment Setup
```bash
# Clone the repository
git clone [https://github.com/](https://github.com/)[TODO: Username]/EchoCache.git
cd EchoCache

# Create conda environment
conda create -n echocache python=3.10 -y
conda activate echocache

# Install dependencies
pip install -r requirements.txt
# [TODO: Add any specific library like flash-attn if needed]

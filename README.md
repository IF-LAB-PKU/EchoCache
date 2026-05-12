
# EchoCache: Audio-Driven Adaptive Caching for Accelerating Video Diffusion Transformers

<div align="center">

<p>
<a href='https://arxiv.org/abs/xxxx.xxxxx'><img src='https://img.shields.io/badge/Paper-arXiv-red'></a>
<a href='https://example.com/project-page'><img src='https://img.shields.io/badge/Project-Page-blue'></a>
<a href='https://github.com/IF-LAB-PKU/EchoCache'><img src='https://img.shields.io/github/stars/IF-LAB-PKU/EchoCache?style=social'></a>
</p>

[TODO: Insert a Teaser GIF or Model Architecture Image here]
<i>EchoCache dynamically adjusts the refresh rate of DiT latents based on audio saliency anchors, achieving significant acceleration without compromising lip-sync quality.</i>
</div>

---

## 🔥 News
* `2025/05` 🚀 **EchoCache** v1.0 code and Appendix experiments are officially released!
* `2025/04` ✨ Support for **Wan2.2-S2V** and **LongCat-Avatar** is now integrated.
* `2025/04` 📄 Our paper is available on arXiv.

## 💡 Overview
**EchoCache** is an audio-driven adaptive caching mechanism designed for Video Diffusion Transformers (DiT). Unlike uniform caching methods, EchoCache leverages **Cross-modal Saliency Anchors** to sense the energy fluctuations in audio signals. 

**Key Features:**
- **Dynamic Refreshing:** Automatically allocates more computation to high-energy audio segments (e.g., explosive sounds, rapid speech) and reuses features during silence or steady segments.
- **Adaptive Quantization:** A novel residual quantization manager that minimizes memory overhead while maintaining high fidelity.
- **Plug-and-Play:** Seamlessly integrates with SOTA models like Wan2.2 and LongCat-Avatar without training.

## 🛠️ Installation

### 1. Environment Setup
```bash
# Clone the repository
git clone https://github.com/IF-LAB-PKU/EchoCache.git
cd EchoCache

# Create conda environment
conda create -n echocache python=3.10 -y
conda activate echocache

# Install dependencies
pip install -r requirements.txt
```

### 2. Additional Dependencies
Some sub-projects may require specific dependencies (e.g., FFmpeg, PyTorch extensions). Please refer to the individual README files inside:
- `Wan2.2_echocache/`
- `LongCat-Video_echocache/`

---

## 🧩 Supported Models & Links

EchoCache is designed to work with state-of-the-art video diffusion models. You can obtain their original weights from the official repositories:

| Model | Official Repository | Weight Download (if available) |
|-------|----------------------|--------------------------------|
| **Wan2.2-S2V** | [Wan2.2 GitHub](https://github.com/Wan-Video/Wan2.2) | Follow instructions in the official repo (Hugging Face / ModelScope) |
| **LongCat-Avatar** | [LongCat-Avatar GitHub](https://github.com/meituan-longcat/LongCat-Video) | Check the official repo for pretrained weight links |

> **Note:** EchoCache acts as a plug-and-play caching layer and does **not** alter the original model weights. You must download the base model checkpoints separately.

---

## 🚀 Running the Code

After installing the environment and downloading the required base model weights, follow the steps below to run EchoCache.

### 1. Prepare Pretrained Weights
Place the downloaded weights into the corresponding checkpoint directories. The expected structure:

- For **Wan2.2-S2V**: put checkpoint files under `Wan2.2_echocache/checkpoints/` (or the path expected by the script).
- For **LongCat-Avatar**: put checkpoint files under `LongCat-Video_echocache/checkpoints/`.

Refer to the original model repositories for exact weight formats and paths.

### 2. Run EchoCache Demos

#### 📁 Wan2.2-S2V + EchoCache
```bash
cd Wan2.2_echocache
bash run_s2v_echocache.sh
```
The script `run_s2v_echocache.sh` supports common arguments such as:
- `--audio` : Path to input audio (e.g., `.wav`, `.mp3`)
- `--image` : Path to input image (e.g., `.jpg`, `.png`)
- `--selected_ratio` : Ratio of latents to recompute
- `--quantize_ratio` : similarity threshold to quantize cahce
- `--need_ffn` : whether to do complete ffn computation

You can directly edit the shell script or pass arguments accordingly.

#### 📁 LongCat-Avatar + EchoCache
```bash
cd LongCat-Video_echocache
bash run_echocache.sh
```
Similarly, `run_echocache.sh` accepts parameters to control audio input, output path, and caching behaviour. Detailed usage is provided in the header of the script.

### 3. Customization
For advanced usage (e.g., adjusting saliency anchor sensitivity, residual quantization bit‑width), see the configuration files in each sub‑folder. All hyperparameters are documented in the accompanying appendix of our paper.

---

## 🙏 Acknowledgement
We sincerely thank the teams behind **Wan2.2** and **LongCat-Avatar** for making their models publicly available. This project heavily relies on their excellent open‑source contributions.

Additionally, we thank the developers of the following libraries:
- PyTorch, Diffusers, Hugging Face Transformers
- FFmpeg-python, librosa, and scipy for audio processing

---

## 📜 Citation
If you find EchoCache useful for your research, please cite our paper:

```bibtex
@article{echocache2025,
  title   = {EchoCache: Audio-Driven Adaptive Caching for Accelerating Video Diffusion Transformers},
  author  = {},
  journal = {},
  year    = {2026}
}
```

---

## 📄 License
This project is released under the [MIT License](LICENSE).  
**Note:** The base models (Wan2.2, LongCat-Avatar) may have their own licenses – please ensure compliance when using them.

---

## 📬 Contact
For questions or collaboration, please open an issue on GitHub or contact [your-email@example.com].
```

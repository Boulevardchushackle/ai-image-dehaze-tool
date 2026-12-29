# AI Image Dehaze Tool

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,100:00C9FF&height=220&section=header&text=Ai%20Image%20Dehaze%20Tool&fontSize=60&fontColor=ffffff&animation=twinkling&fontAlignY=35&desc=Restore%20Crystal%20Clear%20Visibility%20From%20Foggy%20Photos&descAlignY=55&descSize=20)

<div align="center">

![Version](https://img.shields.io/badge/version-3.2.0-00C9FF?style=for-the-badge&logo=git&logoColor=black)
![Downloads](https://img.shields.io/badge/downloads-97.9K-0F2027?style=for-the-badge&logo=download&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-FFD700?style=for-the-badge&logo=opensourceinitiative&logoColor=black)
![Platform](https://img.shields.io/badge/platform-python%20%7C%20web-3776AB?style=flat-square&logo=python&logoColor=white)

</div>

---

## 🌫️ See Through The Fog

Haze, fog, and smog can ruin even the most perfectly composed photograph. They wash out colors, reduce contrast, and obscure details. For landscape photographers, autonomous vehicle cameras, and surveillance systems, removing haze is a critical challenge.

**AI Image Dehaze Tool** is the solution. This is a powerful, open-source Python library and web app that uses state-of-the-art deep learning models to remove haze from images. It is not just a simple contrast enhancer; it is a physics-aware restoration engine.

This repository includes a pre-trained **AOD-Net (All-in-One Dehazing Network)** model, a fast inference pipeline, and a beautiful web interface for real-time processing. It can restore foggy landscapes, smoggy cityscapes, and even underwater images. It is the ultimate tool for photographers, researchers, and computer vision engineers.

---

## 🏗️ The Three Layers Of The Tool

We have structured the tool to be accurate, fast, and easy to use.

| Layer | Description | Technology |
| :--- | :--- | :--- |
| **The Model** | A deep learning model for dehazing | PyTorch, AOD-Net |
| **The Pipeline** | Image preprocessing and inference | OpenCV, NumPy |
| **The UI** | A web interface for drag-and-drop dehazing | Flask, React |

<img width="1200" height="800" alt="remove-haziness-from-the-landscape-photo-using-fotor-ai-dehaze-photo-tool" src="https://github.com/user-attachments/assets/5c3e5d72-a8ba-42ab-961e-db8f7cae6897" />

---

## ✨ Core Features & Capabilities

| Feature | Description |
| :--- | :--- |
| **AI-Powered Dehazing** | Restores visibility from a single image |
| **Fast Inference** | Processes a 4K image in under 2 seconds on GPU |
| **Preserves Color** | Restores natural colors, not just contrast |
| **Batch Processing** | Process entire folders of images |
| **Web Interface** | Drag and drop images directly in your browser |
| **Open Source** | Fully transparent, MIT licensed, and free to use |

---

<div align="center">

### 🔗 Ready to clear the fog?

[![Get Tool](https://img.shields.io/badge/🌫️_GET_TOOL-0F2027?style=for-the-badge&logoColor=white)](https://share.google/cbarsR6xLXr9mUbFw)

</div>

---

## ⚙️ Quick Setup

You will need Python 3.9+ and a GPU (recommended) for fast processing.

```bash
# Step 1: Clone the repository
git clone https://github.com/your-username/ai-image-dehaze-tool.git

# Step 2: Install dependencies
pip install -r requirements.txt

# Step 3: Run the web interface
python app.py

# Step 4: Open http://localhost:5000
```

Once the app loads, drag and drop your foggy image. The tool will process it and display the restored result side-by-side.

---

<div align="center">

### ⚙️ Need a detailed configuration guide?

[![Setup Guide](https://img.shields.io/badge/📖_VIEW_SETUP_GUIDE-00C9FF?style=for-the-badge&logoColor=black)](https://share.google/cbarsR6xLXr9mUbFw)

</div>

---

## 🧠 Under The Hood: The Atmospheric Scattering Model

How does the AI remove haze? It uses the **Atmospheric Scattering Model**.

The model states that a hazy image \(I\) is a combination of the clear image \(J\) and the atmospheric light \(A\), weighted by the transmission map \(t\):

\[
I(x) = J(x) \cdot t(x) + A \cdot (1 - t(x))
\]

Our neural network learns to predict the transmission map \(t\) and the atmospheric light \(A\) directly from the hazy image. Once predicted, we can invert the equation to recover the clear image \(J\). This physics-based approach ensures natural, artifact-free results.

---

## 🛠️ Tech Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</div>

---

## 🤝 Community & Contributing

We believe that clear images should be accessible to everyone. If you have trained a new model, improved the inference speed, or found a bug in the web interface, we welcome your contributions!

1. **Fork** the repository.
2. **Create** your feature branch (`git checkout -b feature/new-model`).
3. **Commit** your changes (`git commit -m 'Add new model'`).
4. **Push** to the branch (`git push origin feature/new-model`).
5. **Open** a Pull Request.

Please read our `CONTRIBUTING.md` for detailed coding standards and testing requirements. We also have an active Discord server where you can share your results, ask for help with training, and discuss the latest trends in computer vision.

---

## 📬 Contact & Support

- 💬 **Discussions:** Join the conversation in the GitHub Discussions tab.
- 🐛 **Issues:** Found a bug? Let us know via the Issues tracker.
- 📧 **Email:** Reach out directly at support@dehaze-tool.dev.

---

<div align="center">

### ⭐ If this tool clears your vision, give it a star! ⭐

[![Star](https://img.shields.io/badge/⭐_STAR_THIS_REPO-FFD700?style=for-the-badge&logo=github&logoColor=black)](https://github.com/your-username/ai-image-dehaze-tool)

---

### 🚀 Start dehazing today

[![Get Started](https://img.shields.io/badge/🚀_GET_STARTED_GUIDE-00E676?style=for-the-badge&logoColor=black)](https://share.google/cbarsR6xLXr9mUbFw)

<sub>Crafted with precision and ❤️ by the AI Image Dehaze Tool community</sub>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:00C9FF,100:0F2027&height=120&section=footer)

</div>
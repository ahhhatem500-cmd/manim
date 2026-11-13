<div align="center">

# 🎬 Visualized Math

### Animated explanations of engineering &amp; mathematical ideas

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/Manim%20CE-1C1C1C?style=for-the-badge&logoColor=white" alt="Manim" />

<sub>Scene code behind <b>Visualized Math</b> — where hard ideas become obvious visuals.</sub>

</div>

---

## 📖 About

This repository holds the **Manim scenes** I write to explain communication systems, signals, and mathematics visually.

Instead of memorising formulas, the goal is to *see* what they actually do:

- how a signal is built out of sinusoids
- what modulation really changes
- why the Fourier transform works
- how sampling and quantisation affect information

## 🧰 Requirements

- Python 3.9+
- [Manim Community Edition](https://www.manim.community/)

## ⚙️ Installation

```bash
git clone https://github.com/ahhhatem500-cmd/manim.git
cd manim

python -m venv .venv

# Windows
.venv\Scripts\activate
# Linux / macOS
source .venv/bin/activate

pip install manim
```

## ▶️ Rendering

```bash
# low quality while iterating (fast)
manim -pql scene.py MyScene

# high quality for publishing
manim -pqh scene.py MyScene
```

Renders land in `media/videos/`.

## 🎯 Topics I'm Visualising

| Area | Ideas |
| :--- | :---- |
| **Signals** | sinusoids, Fourier series, spectra |
| **Communications** | AM / FM, QAM constellations, OFDM |
| **Mathematics** | calculus intuition, complex numbers |
| **Information** | sampling, quantisation, coding |

## 📫 Contact

- **GitHub** — [@ahhhatem500-cmd](https://github.com/ahhhatem500-cmd)
- **LinkedIn** — [Ahmed Hatem](https://www.linkedin.com/in/ahmed-hatem-5674a7391)
- **Telegram** — [@Eng_Ahmed_Hatem1030](https://t.me/Eng_Ahmed_Hatem1030)
- **Email** — [ahhhatem500@gmail.com](mailto:ahhhatem500@gmail.com)

---

<div align="center">
<sub>Built with ❤️ and <b>Manim</b></sub>
</div>

### Hi, I'm Iskender 👋

**ML engineer making neural networks small enough to run on robots and chips.**

I work on quantization, TinyML and edge AI: taking models trained in float and getting them to run in low-bit fixed-point arithmetic on small hardware without falling apart. I'm finishing a BSc in Computer Engineering at BME (Budapest) and heading into an MSc in embedded systems.

- 🔬 Research on low-bit quantization: 3rd Prize, ELTE Student Research Conference (TDK), Autumn 2026
- 🦾 Building **Berkut**, a 3D-printed desk robot arm, to run a quantized model on-device
- 🛠️ AI Engineer Intern at Digital Energy AI (RAG for regulatory compliance)
- 📊 Data Science Research Intern at HSDS-Lab, BME

🌐 [imanaliev.dev](https://imanaliev.dev) · 💼 [LinkedIn](https://www.linkedin.com/in/iskender-imanaliev)

---

## Featured work

### ⚡ [Fixed-point quantization for neural networks](https://github.com/Iskken/fixed-point-quantization-nn)
How far can you push a network into low-bit fixed-point before it breaks, and how do you get the accuracy back?

- **BSc thesis**, *Post-training quantization in resource-efficient neural networks*: where PTQ breaks down in fixed-point nets and how layer-by-layer quantization recovers much of the loss (MLPs, CNNs, ResNet-20 on CIFAR-10).
- **TDK paper**, *Quantization-Aware Training with a Piecewise-Linear Staircase Nonlinearity* (with Azim Maksatbek uulu): a differentiable staircase quantizer tested against the straight-through estimator (STE), EWGS and DSQ. An honest negative result: on ResNet-20 at 2 bits the plain STE still wins (90.03% vs 83.28%), and the loss comes from the gradient, not the forward pass.
- Also mapped "gradient deadlock", where weight updates smaller than one quantization step get rounded away.

`PyTorch` `NumPy` `ResNet-20` `CIFAR-10` `QAT` `PTQ`

<p align="center">
  <img src="Quantization2.png" width="520" alt="Float vs quantized network predictions at 2, 4, 6 and 8 fractional bits"/>
</p>

### 🦾 [Berkut](https://github.com/Iskken/berkut) · *in progress*
A 3D-printable desk robot arm designed from scratch: CAD, ESP32 firmware and kinematics. The goal is to run a quantized model on the arm itself.

`ESP32` `CAD` `kinematics` `3D printing`

### 📈 [Echoes of Longevity](https://github.com/Iskken/Echoes-of-Longevity-Research)
How ideas about healthy ageing spread across PubMed, news, Reddit and YouTube from 2010 to 2025, on a corpus of about 170k documents. Topic modelling (BERTopic), emotion classification, interrupted time series and Granger causality.
**1st Place + Heller Farkas Foundation Special Award, BME TDK 2025 · 2nd Place, EELISA 2026.**

`BERTopic` `Transformers` `statsmodels` `pandas`

### 🔍 [GlassBoxML](https://github.com/Iskken/GlassBoxML)
Classic ML algorithms written from scratch in NumPy, with a pytest suite, a FastAPI demo app, Docker, Kubernetes and CI on GitHub Actions and Jenkins.

`NumPy` `FastAPI` `Docker` `Kubernetes` `CI/CD`

---

## Toolbox

**ML:** PyTorch · NumPy · scikit-learn · Hugging Face Transformers · quantization (PTQ/QAT) · RAG/LLMs
**Embedded:** C · C++ · ESP32 · 3D printing
**Engineering:** Python · Java · SQL · FastAPI · Docker · Kubernetes · AWS · GitHub Actions

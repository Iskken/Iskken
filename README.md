## Projects

### [GlassBoxML](https://github.com/Iskken/GlassBoxML)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)
![MIT License](https://img.shields.io/badge/license-MIT-yellow?style=for-the-badge)

GlassBoxML — A machine learning library built from scratch in NumPy, with no scikit-learn under the hood. Implements linear regression, logistic regression, decision trees, KNN, and random forests (with bootstrap aggregation and out-of-bag scoring), all covered by a 31-test pytest suite. Includes an interactive FastAPI + Chart.js webapp for training and visualizing each model live in the browser, fully containerized with Docker and deployed to Kubernetes via minikube, with CI/CD running in parallel on both GitHub Actions and a self-hosted Jenkins pipeline.
<p align="center">
  <img src="GBML_RandomForest.png" width="400" alt="Random Forest decision regions"/>
  <img src="GBML_linearRegression.png" width="400" alt="Linear regression fit"/>
</p>

### [Resource-Efficient Neural Networks (Quantization)](https://github.com/Iskken/fixed-point-quantization-nn)
![Python](https://img.shields.io/badge/python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/numpy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![scikit--learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=Matplotlib&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=Jupyter&logoColor=white)

Resource-Efficient Neural Networks (Quantization) — A research project investigating fixed-point quantization for neural network compression, covering post-training quantization (PTQ), quantization-aware training (QAT), and a custom differentiable quantization method. Identified and characterized "gradient deadlock" — a failure mode where weight updates smaller than the quantization step get erased by rounding — and tested gradient scaling and explicit error accumulation as fixes. Designed a parameterized differentiable stair non-linearity with a curriculum-based annealing schedule, letting models train through hard quantization constraints and ultimately outperform the standard PTQ baseline. Experiments progressed from linear regression (isolating how input conditioning affects quantization error) through non-linear targets to a two-layer neural network, analyzing how bit allocation and numerical conditioning shape quantized model accuracy.
<p align="center">
  <img src="Quantization1.png" width="400" alt="Random Forest decision regions"/>
  <img src="Quantization2.png" width="400" alt="Linear regression fit"/>
</p>

### [Echoes of Longevity](https://github.com/Iskken/Echoes-of-Longevity-Research)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Transformers](https://img.shields.io/badge/Transformers-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![Sentence-Transformers](https://img.shields.io/badge/Sentence--Transformers-FF6F00?style=for-the-badge&logoColor=white)
![BERTopic](https://img.shields.io/badge/BERTopic-0A66C2?style=for-the-badge&logoColor=white)
![spaCy](https://img.shields.io/badge/spaCy-09A3D5?style=for-the-badge&logo=spacy&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-3776AB?style=for-the-badge&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)

Echoes of Longevity — Healthy Ageing Narratives in Science, News, and Social Media
A research project studying how ideas about healthy ageing, longevity, and biohacking circulate and evolve across scientific, journalistic, and social media discourse from 2010 to 2025. Built a cross-platform corpus spanning PubMed, news outlets, Reddit, and YouTube, and applied topic modeling, transformer-based sentiment and emotion analysis, interrupted time-series methods, and Granger causality to trace how narratives emerge, spread, and shift over time. Found that vocabulary follows a consistent "mechanism-to-action" gradient — from PubMed's clinical language to news's human-interest framing to YouTube's advice-driven tone to Reddit's community-protocol style — while sentiment converges toward cautious optimism across all platforms. Identified selective cross-platform lead-lag effects (e.g., YouTube coverage anticipating later news reporting on cardiovascular disease) and showed that COVID-19 acted as an emotional turning point that normalized rather than diminished public engagement with longevity topics. Won 1st Place with Special Recognition at BME's TDK Student Scientific Conference and 2nd Place at EELISA.
<p align="center">
  <img src="Echoes_of_Longevity1.png" width="600" alt="Data collection and analysis workflow"/>
</p>
<p align="center">
  <img src="Echoes_of_Longevity2.png" width="700" alt="Normalized weekly attention for Epigenetics and Methylation across platforms"/>
</p>

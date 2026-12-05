<p align="center">
  <a href="https://www.youtube.com/@codeudaan">
    <img src="./codeudaan-logo.png" alt="CodeUdaan logo" width="160" />
  </a>
</p>

<h1 align="center">AI/ML Engineering</h1>

<p align="center"><strong>From your first NumPy array to a model you can train, evaluate, and serve.</strong></p>

<p align="center">By <strong>Devidutta Das</strong>, founder of CodeUdaan</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-AI%20%2F%20ML-4338CA?style=for-the-badge&logo=python&logoColor=white" alt="AI/ML with Python" />
</p>

<p align="center">
  <img src="https://cdn.simpleicons.org/numpy/4DABCF" width="36" alt="NumPy" /> &nbsp;
  <img src="https://cdn.simpleicons.org/pandas/7C6EF2" width="36" alt="pandas" /> &nbsp;
  <img src="https://cdn.simpleicons.org/scikitlearn/F7931E" width="36" alt="scikit-learn" /> &nbsp;
  <img src="https://cdn.simpleicons.org/pytorch/EE4C2C" width="36" alt="PyTorch" /> &nbsp;
  <img src="https://cdn.simpleicons.org/fastapi/009688" width="36" alt="FastAPI" />
</p>

<p align="center">
  <a href="#what-youll-get">What you'll get</a> ·
  <a href="#start-with-numpy">Start with NumPy</a> ·
  <a href="#learning-roadmap">Roadmap</a> ·
  <a href="#watch-on-codeudaan">Videos</a>
</p>

---

## Overview

**AI/ML Engineering** is a hands-on learning repository and Python reference for building machine learning systems. It starts with NumPy, where you learn to represent and transform numerical data. The roadmap then moves through data analysis, classical machine learning, deep learning, pretrained AI models, and deployment.

I'm building this repository alongside my own AI/ML learning and CodeUdaan tutorials. If you know basic Python, you can work through the lessons in order. If you're already building a project, use the examples to look up a concept and test it on your own data.

## What You'll Get

| Resource | How to use it |
| --- | --- |
| **Concept notes** | Review what an operation does, what assumptions it makes, and how to interpret its output. |
| **Runnable Python examples** | Change an input and see how the shape, values, or predictions change. |
| **Practice prompts** | Apply a concept to a different input and explain the result in your own words. |
| **Project references** | Revisit patterns for cleaning data, training a baseline, evaluating results, and serving predictions as those modules are added. |

For each lesson, read the notes, predict the output, run the example, and change one input. Use the result to check your understanding.

## Start with NumPy

**First module · NumPy Basics 01**

| File | Purpose |
| --- | --- |
| [`NumPy/numpy_basics_01.py`](./NumPy/numpy_basics_01.py) | Python examples for exploring NumPy basics |
| [`numpy_basics_01.md`](./numpy_basics_01.md) | Companion lesson notes |
| [`requirements.txt`](./requirements.txt) | Python dependencies |

When working with a NumPy array, check its **shape**, **data type**, and what each **axis** represents. If `marks` has one row per student and one column per subject, `marks.mean(axis=0)` returns one average per subject. `marks.mean(axis=1)` returns one average per student.

### Run the first example

Run these commands from the repository root in Windows PowerShell with Python 3.12 or later.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install numpy==2.5.5
.\.venv\Scripts\python.exe .\NumPy\numpy_basics_01.py
```

**Try it:** Create a marks array for three students and two subjects. Print its shape, add five bonus marks to the first subject, and calculate the average for each subject.

## Learning Roadmap

NumPy is the starting module. The remaining stages are planned.

| Stage | Libraries | What you'll practice |
| --- | --- | --- |
| **Numerical computing** | NumPy | Create arrays, inspect shapes and data types, slice data, and apply vectorized operations. |
| **Data analysis** | pandas, Matplotlib, Seaborn | Load datasets, handle missing values, and visualize distributions and relationships. |
| **Machine learning** | scikit-learn | Train regression and classification baselines, build preprocessing pipelines, and choose evaluation metrics. |
| **Deep learning** | PyTorch | Work with tensors, write training loops, and compare training and validation results. |
| **Pretrained AI models** | Hugging Face Transformers | Explore tokenization, embeddings, and inference with pretrained models. |
| **Model deployment** | FastAPI | Serve a trained model through a prediction endpoint and test it with sample requests. |

## How the Skills Fit Together

Suppose you're predicting house prices from a CSV. Start with a simple baseline that predicts the median training-set price for every house. Compare your model with that baseline using mean absolute error, which expresses the average size of a prediction error in the same units as the price.

```mermaid
flowchart TD
    A["Inspect the dataset"] --> B["Split training, validation, and test data"]
    B --> C["Fit preprocessing and train on training data"]
    C --> D{"Beats the baseline on validation data?"}
    D -->|No| E["Review errors, features, and assumptions"]
    E --> C
    D -->|Yes| F["Evaluate on the held-out test set"]
    F --> G["Package preprocessing and model for deployment"]
```

Fit scaling and imputation on the training data. Reuse those same transformations for validation, testing, and incoming prediction requests.

## Watch on CodeUdaan

| Video | When to watch |
| --- | --- |
| [Python Installation on Windows 10/11](https://www.youtube.com/@codeudaan/search?query=Python%20Installation) | Before running the first NumPy example if you're setting up Python on Windows. |
| [GitHub Crash Course for Beginners](https://www.youtube.com/@codeudaan/search?query=GitHub%20Crash%20Course) | Before publishing your own practice code or organizing a learning repository. |
| [Building the SatQuery AI Frontend](https://www.youtube.com/@codeudaan/search?query=Build%20SatQuery%20AI%20Frontend) | When you want to see how the user interface for an AI project comes together. |

[Explore the CodeUdaan YouTube channel](https://www.youtube.com/@codeudaan)

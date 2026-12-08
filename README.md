# Day 9 – Conda & Jupyter Notebook Setup 🐍

## 📌 About the Project

This project focuses on setting up a Python development environment using Conda and JupyterLab. It includes creating a virtual environment, installing essential Python libraries, and running Jupyter Notebook for data analysis.

## 🎯 Objectives

- Install and use Conda.
- Create a separate Python virtual environment.
- Install JupyterLab.
- Execute Python code in Jupyter Notebook.
- Prepare an environment for data analysis and machine learning.

## 🛠️ Technologies Used

- Python
- Anaconda / Miniconda
- Conda
- JupyterLab
- Pandas
- NumPy
- Matplotlib

## ⚙️ Setup Instructions

**1. Create a Conda environment**

```bash
conda create -n ten-day9 python=3.11 -y
```

**2. Activate the environment**

```bash
conda activate ten-day9
```

**3. Install required libraries**

```bash
pip install jupyterlab pandas numpy matplotlib
```

**4. Launch JupyterLab**

```bash
jupyter lab
```

## 💻 Sample Python Code

```python
import pandas as pd
import numpy as np

data = {
    "Name": ["Anu", "Bala", "Charan"],
    "Marks": [85, 90, 78]
}

df = pd.DataFrame(data)

print(df)
print("Average Marks:", df["Marks"].mean())
```

## 📂 Project Structure

```text
Day-9-Conda-Jupyter-Notebook-Setup/
│
├── README.md
├── requirements.txt
└── Day9_Jupyter_Setup.ipynb
```

## 📚 Learning Outcomes

- Understanding Conda environments.
- Installing Python packages.
- Working with JupyterLab.
- Executing Python code in notebooks.
- Learning basic data analysis using Pandas and NumPy.

## 👩‍💻 Internship Details

- **Organization:** The Entrepreneurship Network (TEN)
- **Domain:** Artificial Intelligence & Machine Learning
- **Task:** Day 9 – Conda & Jupyter Notebook Setup

---

⭐ *Learning Python, Exploring Data, Building Skills!*

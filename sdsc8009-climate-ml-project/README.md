# SDSC8009 Group Project: Climate Resilience Machine Learning Analysis
# SDSC8009 小组项目：气候韧性机器学习分析

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.0+-orange.svg)](https://scikit-learn.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## 📖 Project Overview / 项目概述

This is a group project for SDSC8009 course, focusing on climate resilience simulation data analysis using multiple machine learning algorithms. The project includes comprehensive EDA, four different ML models, a final report, and presentation slides.

这是 SDSC8009 课程的小组项目，使用多种机器学习算法对气候韧性模拟数据进行分析。项目包含完整的探索性数据分析、四种不同的机器学习模型、最终报告和演示文稿。

---

## 🎯 Objectives / 项目目标

| Objective / 目标 | Description / 描述 |
|----------------|-------------------|
| **Exploratory Data Analysis** | Comprehensive data exploration and visualization |
| **Predictive Modeling** | Build and compare multiple regression models |
| **Model Evaluation** | Evaluate model performance using various metrics |
| **Feature Analysis** | Identify key factors affecting climate resilience |
| **Communication** | Present findings in report and presentation |

---

## 📊 Dataset / 数据集

| Attribute / 属性 | Value / 值 |
|----------------|-------------|
| **File Name** | climate_resilience_simulation_dataset.csv |
| **Records** | Multiple simulation records |
| **Features** | Climate, economic, and social indicators |
| **Data Type** | CSV |
| **File Size** | ~36 KB |

---

## 🛠️ Machine Learning Models / 机器学习模型

### 1. Ridge Regression / 岭回归
- **Notebook:** `Ridge Regression Model.ipynb`
- **Regularization:** L2 penalty
- **Use Case:** Handle multicollinearity

### 2. Lasso Regression / Lasso 回归
- **Notebook:** `Lasso Regression Model.ipynb`
- **Regularization:** L1 penalty
- **Use Case:** Feature selection

### 3. Random Forest / 随机森林
- **Notebook:** `Random Forest.ipynb`
- **Type:** Ensemble learning
- **Use Case:** Non-linear relationships

### 4. Gradient Boosting / 梯度提升
- **File:** `Gradient Boosting algorithm.zip` (extract to use)
- **Type:** Sequential ensemble
- **Use Case:** High predictive accuracy

---

## 📁 Project Structure / 项目结构

```
sdsc8009-climate-ml-project/
├── 📓 EDA+plot.ipynb                  # Exploratory Data Analysis
├── 📓 Ridge Regression Model.ipynb    # Ridge regression implementation
├── 📓 Lasso Regression Model.ipynb    # Lasso regression implementation
├── 📓 Random Forest.ipynb             # Random Forest implementation
├── 📦 Gradient Boosting algorithm.zip # Gradient Boosting (compressed)
├── 📊 climate_resilience_simulation_dataset.csv
├── 📄 Report.pdf                      # Final project report
├── 📊 SDSC8009 PrePPT.pptx           # Presentation slides
├── 📄 README.md                       # This file
└── 📄 requirements.txt                # Python dependencies
```

---

## 🚀 Quick Start / 快速开始

### 1. Clone Repository / 克隆仓库

```bash
git clone https://github.com/Moshenluo/sdsc8009-climate-ml-project.git
cd sdsc8009-climate-ml-project
```

### 2. Create Virtual Environment / 创建虚拟环境

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**Mac/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies / 安装依赖

```bash
pip install -r requirements.txt
```

### 4. Extract Gradient Boosting / 解压梯度提升文件

```bash
unzip "Gradient Boosting algorithm.zip"
```

### 5. Run Analysis / 运行分析

**Start with EDA:**
```bash
jupyter notebook "EDA+plot.ipynb"
```

**Run Models:**
```bash
jupyter notebook "Ridge Regression Model.ipynb"
jupyter notebook "Lasso Regression Model.ipynb"
jupyter notebook "Random Forest.ipynb"
```

---

## 📊 Deliverables / 交付物

| File / 文件 | Type / 类型 | Description / 描述 |
|-----------|-----------|------------------|
| **EDA+plot.ipynb** | Jupyter Notebook | Exploratory data analysis |
| **Ridge Regression Model.ipynb** | Jupyter Notebook | Ridge regression implementation |
| **Lasso Regression Model.ipynb** | Jupyter Notebook | Lasso regression implementation |
| **Random Forest.ipynb** | Jupyter Notebook | Random Forest implementation |
| **Gradient Boosting algorithm.zip** | Compressed | Gradient Boosting code |
| **Report.pdf** | PDF Document | Final project report |
| **SDSC8009 PrePPT.pptx** | PowerPoint | Presentation slides |

---

## 📈 Model Comparison / 模型比较

| Model / 模型 | Regularization | Feature Selection | Non-linear | Best For / 适用 |
|------------|---------------|------------------|-----------|-------------|
| **Ridge** | L2 | ❌ | ❌ | Multicollinearity |
| **Lasso** | L1 | ✅ | ❌ | Feature selection |
| **Random Forest** | None | ✅ | ✅ | Complex patterns |
| **Gradient Boosting** | None | ✅ | ✅ | Maximum accuracy |

---

## 📝 Usage Instructions / 使用说明

### Run Complete Analysis / 运行完整分析

1. **Exploratory Analysis:**
   - Open `EDA+plot.ipynb`
   - Run all cells to understand data

2. **Model Training:**
   - Open each model notebook
   - Run cells sequentially
   - Compare results

3. **Review Report:**
   - Open `Report.pdf` for detailed findings
   - Review methodology and results

4. **Presentation:**
   - Open `SDSC8009 PrePPT.pptx`
   - Review slides for presentation

---

## ⚠️ Notes / 注意事项

- This is a **group project** for SDSC8009 course
- Gradient Boosting file is compressed to save space
- Report and PPT are in PDF and PowerPoint formats
- All notebooks should be run in sequence for best results

---

## 📄 License / 许可证

This project is licensed under the MIT License.

本项目采用 MIT 许可证。

---

## 👥 Group Members / 小组成员

**Course:** SDSC8009
**Project Type:** Group Assignment
**Institution:** City University
**Date:** 2024-11

---

## 📧 Contact / 联系方式

**GitHub:** https://github.com/Moshenluo
**Repository:** https://github.com/Moshenluo/sdsc8009-climate-ml-project

---

**⭐ If you find this project helpful, please give it a star!**

**⭐ 如果觉得这个项目有帮助，请给一个 Star！**

---

*Last updated: 2026-03-13*
*最后更新：2026-03-13*

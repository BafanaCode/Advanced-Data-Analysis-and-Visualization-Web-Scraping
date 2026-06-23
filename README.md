# 🏃 Data Analysis & Visualization — Two Oceans Marathon Web Scraping

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white)
![Status](https://img.shields.io/badge/Status-Academic_Project-lightgrey?style=for-the-badge)

A Python data analysis project that scrapes and analyses real race results from the **Two Oceans Marathon**, one of South Africa's most iconic ultramarathons. The project covers the full data pipeline — from web scraping and data cleaning through to exploratory analysis and visualisation.

---

## 📋 Table of Contents

- [About the Project](#about-the-project)
- [Dataset](#dataset)
- [Visualisations](#visualisations)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [What I Learned](#what-i-learned)
- [Future Improvements](#future-improvements)

---

## About the Project

This project was completed as part of an Advanced Data Analysis and Visualisation module. Race result data from the Two Oceans Marathon was scraped from the web, cleaned, and then explored through a series of visualisations to uncover patterns in runner performance. A written report summarising the findings is included in the repo.

> 🎯 End-to-end data project: web scraping → data cleaning → EDA → visualisation → written report.

---

## 📊 Dataset

- **Source:** Two Oceans Marathon official results (scraped)
- **Files:** `2Oceans_race_results.csv` (raw), `2Oceans_clean.csv` (cleaned)
- **Contents:** Runner finish times, categories, positions, and other race metadata

---

## 🖼️ Visualisations

The notebook generates 7 charts saved as PNG files:

| File | Description |
|------|-------------|
| `fig1_bar_chart.png` | Category/group bar chart |
| `fig2_line_chart.png` | Trend analysis over groups |
| `fig3_histogram.png` | Distribution of finish times |
| `fig4_scatter.png` | Scatter plot of performance relationships |
| `fig5_boxplot.png` | Statistical spread by group |
| `fig6_heatmap.png` | Correlation heatmap |
| `fig7_ml_evaluation.png` | Basic ML model evaluation output |

---

## 🛠️ Tech Stack

| Category        | Technology                        |
|-----------------|-----------------------------------|
| Language        | Python 3                          |
| Notebook        | Jupyter Notebook                  |
| Data Handling   | Pandas                            |
| Visualisation   | Matplotlib, Seaborn               |
| Web Scraping    | BeautifulSoup / Requests          |
| ML (basic)      | Scikit-learn                      |
| Reporting       | PDF report included               |

---

## 📁 Project Structure

```
Advanced-Data-Analysis-and-Visualization-Web-Scraping/
├── Python Notebook.ipynb         # Main analysis notebook
├── 2Oceans_race_results.csv      # Raw scraped data
├── 2Oceans_clean.csv             # Cleaned dataset
├── fig1_bar_chart.png            # Generated visualisations
├── fig2_line_chart.png
├── fig3_histogram.png
├── fig4_scatter.png
├── fig5_boxplot.png
├── fig6_heatmap.png
├── fig7_ml_evaluation.png
├── Report.pdf                    # Written findings report
└── Advanced-Data-Analysis-and-Visualization_PPXVersion.pptx
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- Jupyter Notebook or JupyterLab

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/BafanaCode/Advanced-Data-Analysis-and-Visualization-Web-Scraping.git
   cd Advanced-Data-Analysis-and-Visualization-Web-Scraping
   ```

2. **Install required libraries**
   ```bash
   pip install pandas matplotlib seaborn requests beautifulsoup4 scikit-learn notebook
   ```

3. **Open the notebook**
   ```bash
   jupyter notebook "Python Notebook.ipynb"
   ```

---

## 📚 What I Learned

- Scraping structured data from web pages using BeautifulSoup and Requests
- Cleaning and transforming raw scraped data with Pandas
- Producing a range of visualisations (distributions, correlations, trends) with Matplotlib and Seaborn
- Interpreting and communicating data findings in a written report
- Applying a basic machine learning model and evaluating its output

---

## 🔮 Future Improvements

- [ ] Scrape multiple years of results to analyse performance trends over time
- [ ] Add interactive visualisations using Plotly
- [ ] Build a simple web dashboard to display the results
- [ ] Expand ML modelling with more features and evaluation metrics

---

## 👨‍💻 Author

**Luyanda Nhlapho**
📍 Kimberley, South Africa
🎓 Advanced Diploma in ICT – Sol Plaatje University

[![GitHub](https://img.shields.io/badge/GitHub-BafanaCode-181717?style=flat-square&logo=github)](https://github.com/BafanaCode)

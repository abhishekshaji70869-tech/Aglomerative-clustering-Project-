[Uploading repository_readme.md…]()
# Hierarchical Clustering on Video Game Data

An exploratory machine learning notebook demonstrating **Hierarchical Clustering** in Python using video game critic ratings and global sales data.

## Overview

This repository contains a Jupyter Notebook that walks through hierarchical clustering from intuition to dataset exploration:

* **Toy Clustering Walkthrough:** Groups a small sample of video games (`A`–`J`) by critic rating and global sales to illustrate natural cluster structure and outliers.
* **Dendrograms & Cut-Off Thresholds:** Visualizes merge distances with a dendrogram and applies a cut-off threshold to form clusters.
* **Linkage Method Comparison:** Compares **Single**, **Complete**, **Average**, and **Ward** linkage side-by-side in a summary comparison and multi-panel plot to show how each strategy behaves with cluster shapes and noise.
* **Synthetic Video Game Dataset (200 Rows):** Generates and inspects a 200-row dataset (`GameID`, `Platform`, `Genre`, `Critic_Score`, and `Global_Sales (M)`) along with wide visualizations.

## Tech Stack

* `pandas`
* `numpy`
* `matplotlib`
* `seaborn`
* `scipy`
* `scikit-learn`

## Installation

Install the required libraries before running the notebook:

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn jupyter
```

## Usage

1. Clone or download the repository to your device.
2. Open the `.ipynb` notebook in Jupyter Notebook, JupyterLab, or your preferred notebook environment.
3. Run the cells sequentially from top to bottom.

## Notes

* The 200-row video game dataset used in the notebook is synthetically generated for experimentation and visualization.

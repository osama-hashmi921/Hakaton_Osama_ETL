# Banggood Products Dashboard 🛒📊

An interactive web dashboard built with **Streamlit**, **Pandas**, and **Matplotlib** to explore, filter, and visualize scraped product data from Banggood.

---

## Features ✨
- **Interactive Data Grid:** View the complete dataset with real-time product counts.
- **Advanced Sidebar Filters:**
  - Filter by **Main Category** (multi-select).
  - Filter by **Price Range (USD)** (slider).
  - Filter by **Rating Range** (slider).
- **Data Visualizations:**
  - 📊 **Products per Main Category:** Bar chart showing product distribution.
  - 💰 **Average Price per Main Category:** Comparison of average pricing across categories.
  - 📉 **Rating vs. Price:** Scatter plot to observe correlation between product cost and customer ratings.
  - ⭐ **Reviews vs. Rating:** Analysis of review volume against product ratings.
  - 🏆 **Top 10 Most Expensive Products:** Horizontal bar chart highlighting premium items.
- **Statistical Summary:** Automated statistical breakdown (`describe()`) for the filtered dataset.

---

## Prerequisites 🛠️
Make sure you have Python installed on your system. You will need the following libraries:
- `streamlit`
- `pandas`
- `matplotlib`

You can install them using pip:
```bash
pip install streamlit pandas matplotlib

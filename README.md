# 🏊‍♂️🎾🚴 MiFitness Data Analysis & Dashboard

A personal data analysis project based on fitness tracking data exported from the **Mi Fitness app by Xiaomi**. The project covers activity data for three sports — **swimming**, **tennis**, and **indoor biking** — recorded throughout **2025**.

---

## 📌 Project Overview

This project walks through the full data pipeline: from raw export to a cleaned dataset to an interactive Power BI dashboard. The goal was to explore and visualize personal fitness patterns using real-world data, applying Python-based data cleaning and Power BI for visual storytelling.

**Sports analyzed:**
- 🏊‍♂️ Swimming
- 🎾 Tennis
- 🚴 Indoor Biking

**Time period:** January – December 2025

---

## 🗂️ Repository Structure

```
📁 MiFitness-Analysis/
│
├── 📁 data/
│   ├── raw/                   # Original CSV exported from Mi Fitness app
│   └── cleaned/               # Cleaned and processed CSV files (one per sport)
│
├── 📁 notebooks/
│   └── fitness_cleaning.ipynb # Jupyter notebook with full cleaning pipeline
│
├── 📁 dashboard/
│   └── fitness_dashboard.pbip # Power BI project file
│
└── README.md
```

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| **Python** | Data cleaning and transformation |
| **Pandas** | DataFrame manipulation |
| **Jupyter (VS Code)** | Interactive notebook environment |
| **Power BI** | Dashboard creation and visualization |
| **Mi Fitness App (Xiaomi)** | Original data source |

---

## 🧹 Data Cleaning Process

The raw CSV exported from Mi Fitness required significant preprocessing before it could be used for analysis. The cleaning steps are fully documented in the Jupyter notebook and include:

- **Filtering** records by sport type (swimming, tennis, indoor biking)
- **Handling missing values** and removing incomplete sessions
- **Standardizing data types** (dates, durations, numeric metrics)
- **Renaming and reorganizing columns** for clarity
- **Exporting** separate cleaned CSV files per sport for use in Power BI

---

## 📊 Power BI Dashboard

The `.pbip` file contains the interactive dashboard built on top of the cleaned data. The dashboard provides visual insights into:

- **Session frequency** and consistency over time
- **Duration and intensity** per sport
- **Monthly trends** across all three activities
- **Comparative views** between swimming, tennis, and indoor biking

> **To open the dashboard:** Use [Power BI Desktop](https://powerbi.microsoft.com/desktop/) and open the `.pbip` file from the `dashboard/` folder.

---

## 🚀 Getting Started

### Prerequisites

- Python 3.x
- Jupyter Notebook (or VS Code with Jupyter extension)
- Required Python libraries:

```bash
pip install pandas
```

- [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free) to view the dashboard

### Running the Notebook

1. Clone this repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
   ```
2. Open `notebooks/fitness_cleaning.ipynb` in VS Code or Jupyter
3. Run all cells to reproduce the cleaned CSV files
4. Open `dashboard/fitness_dashboard.pbip` in Power BI Desktop to explore the visualizations

---

## 📝 Notes

- The raw data was exported manually from the **Mi Fitness** app on a Xiaomi device.
- All data is **personal fitness data** from 2025 and contains no sensitive information beyond activity metrics.
- The `.pbip` format is Power BI's newer project format — make sure your Power BI Desktop is up to date to open it correctly.

---

## 👤 Author

**Paul Lugo**  
📧 paul.eduardo.lugo.rodriguez@gmail.com 
🔗 https://github.com/paul-lugo

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

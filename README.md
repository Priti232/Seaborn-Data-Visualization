# Seaborn-Data-Visualization
Data visualization practice using Seaborn on the Penguins dataset (scatter, joint, box, violin, KDE, heatmap, and pair plots).

# Seaborn Data Visualization

A hands-on Python notebook exploring statistical data visualization using **Seaborn** on the built-in **Penguins** dataset.

## Dataset
- **Source:** `sns.load_dataset('penguins')`
- **Features:** `species`, `island`, `bill_length_mm`, `bill_depth_mm`, `flipper_length_mm`, `body_mass_g`, and `sex`
- **Species distribution:** Adelie (152), Gentoo (124), Chinstrap (68)
- **Island distribution:** Biscoe (168), Dream (124), Torgersen (52)

## What's Inside (`Seaborn.ipynb`)

### 1. Styling & Themes
- Plot styles using `sns.set_style()` (`darkgrid`, `whitegrid`) and `sns.despine()`
- Scaling with `sns.set_context()` (`paper`, `talk`, `notebook`)
- Color palettes (`Set2`, custom palettes)

### 2. Visualizations Covered
- **Relational Plots:** `scatterplot`, `lineplot`
- **Categorical Plots:** `stripplot`, `swarmplot`, `barplot` (including `np.var` estimator), `countplot`, `boxplot`, `violinplot` (including `split=True` and overlaid with `swarmplot`)
- **Distribution Plots:** `histplot` (stacked by `sex`), `kdeplot`, `rugplot`
- **Regression & Joint Plots:** `regplot`, `jointplot` (`scatter`, `kde`, `reg`)
- **Matrix & Multi-plot Grids:** `heatmap` (correlation matrix with `annot=True`), `pairplot`, and custom `PairGrid` (`map_upper` scatter, `map_lower` KDE, `map_diag` histogram)

## Tech Stack
- **Python 3**
- **Seaborn**
- **Pandas**
- **NumPy**
- **Google Colab / Jupyter Notebook**

## How to Run
1. **In Google Colab:** Open `Seaborn.ipynb` and click **Runtime → Run all**.
2. **Locally:**
   ```bash
   git clone [https://github.com/Priti232/Seaborn-Data-Visualization.git](https://github.com/Priti232/Seaborn-Data-Visualization.git)
   cd Seaborn-Data-Visualization
   pip install seaborn pandas numpy jupyter
   jupyter notebook Seaborn.ipynb

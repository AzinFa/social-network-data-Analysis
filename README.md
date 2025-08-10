# Social Media Data Analysis 

This repository contains a Jupyter Notebook for exploratory data analysis on a social network dataset.

## Features
- Initial data inspection: `head()`, `info()`, `describe()`
- Missing value analysis
- Variable profiling (distributions, `value_counts`, histograms, boxplots)
- Basic relationship checks between variables (correlation, pairplots)


> ⚠️ The dataset path in the notebook is currently hardcoded (`/Users/azin/Codes/train.csv`). Before running, update it to `./data/train.csv` or use a parameterized path.

## Quick Start
```bash
python -m venv .venv
source .venv/bin/activate   # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab                 # or: jupyter notebook
```

## Usage
1. Place the dataset file inside the `data/` folder and update the path in the notebook accordingly.
2. Run the cells from top to bottom in order.
3. If plots do not display automatically, add `plt.show()` or save them using `plt.savefig("figs/....png", dpi=200, bbox_inches="tight")`.

## License
MIT

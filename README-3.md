# Data Visualization Storytelling: 55 Years of Global Development

## Project Objective

This project turns a global development dataset into a set of visualizations that tell a coherent story, and a presentation that summarizes the key findings. The focus is on effective communication of insights — choosing the right visualization for each part of the story and crafting a narrative that highlights what matters, not just producing charts.

## Dataset Source

- **Dataset:** Gapminder (life expectancy, population, GDP per capita)
- **Source:** [plotly/datasets](https://github.com/plotly/datasets) — `gapminderDataFiveYear.csv`
- **Rows / Columns:** 1,704 rows × 6 columns
- **Description:** 142 countries, one row per country per 5-year interval from 1952 to 2007, recording population, continent, life expectancy, and GDP per capita.

## Repository Structure

```
data-viz-storytelling-2/
├── README.md
├── data/
│   └── dataset.csv                       # Gapminder dataset
├── notebooks/
│   └── visualization_storytelling.ipynb  # 6 visualizations with titles, labels, legends & explanations
├── images/
│   └── *.png                             # The 6 chart images (also embedded in the notebook & presentation)
├── presentation.pptx                     # Presentation summarizing key findings and visualizations
└── .gitignore
```

## How to Run the Notebook

1. Clone this repository:
   ```bash
   git clone <your-repo-url>
   cd data-viz-storytelling-2
   ```
2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Launch Jupyter and open the notebook:
   ```bash
   jupyter notebook notebooks/visualization_storytelling.ipynb
   ```
4. Run all cells in order (Cell → Run All) to regenerate all 6 charts into `images/`:
   - Global life expectancy over time
   - Life expectancy trends by continent
   - GDP per capita vs. life expectancy (bubble chart)
   - Population by continent, 1952 vs. 2007
   - Life expectancy spread within each continent (box plot)
   - Biggest life expectancy gains and setbacks by country

## Presentation

See [`presentation.pptx`](presentation.pptx) for a slide-by-slide walkthrough of the story: what each visualization shows, the key insight, and how the six findings connect into one narrative about uneven global progress.

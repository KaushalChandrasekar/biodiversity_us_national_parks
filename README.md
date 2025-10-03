# Biodiversity in U.S. National Parks
#  Project Overview

This project explores species and observation data collected by the U.S. National Park Service (NPS).
The goal is to understand patterns of conservation status across taxonomic categories and national parks, and to communicate findings through exploratory data analysis, visualizations, and statistical testing.

The project is designed as a portfolio piece to showcase:

End-to-end data science workflow

Data cleaning & wrangling

Hypothesis testing & statistical analysis

Insightful visualizations

Clear communication in Jupyter Notebook

# Dataset

Two CSV files were used (provided by NPS):

species_info.csv
Metadata on species including scientific_name, common_names, category, and conservation_status.

observations.csv
Observation counts of each species across four national parks (Yellowstone, Yosemite, Bryce, Great Smoky Mountains).

# Data facts

5,634 species across 7 major categories (Mammal, Bird, Fish, Amphibian, Reptile, Vascular Plant, Nonvascular Plant).

4 parks, each with the same species list, but varying observation counts.

~3% of species are at risk (Endangered, Threatened, or of Concern).

Birds and mammals face the highest relative risk.

# Project Workflow

1. Data Acquisition
   
    Load and inspect the CSVs, create a data dictionary, check for missing values.

2. Data Wrangling

    Filled missing conservation_status with "No Intervention".
  
    Joined datasets by scientific_name.
  
    Created new flags: is_at_risk, status_bucket.

3. Exploratory Data Analysis (EDA)

    Species counts by category & conservation status
  
    Observations distribution across parks
  
    Cross-tabs and proportions (e.g., category × risk)

4. Statistical Analysis

    Chi-square test: Risk status depends strongly on taxonomic category.

    Logistic regression: Birds & mammals significantly more likely to be at risk than plants; park effects not significant.

5. Visualization

    11+ charts including bar charts, stacked bars, proportional plots, scatter plots, and a heatmap.

6. Insights & Communication

    Flora dominates species counts, but fauna (birds, mammals) dominate risk.

    Parks differ in observation effort, not in species composition.

    Risk concentration in vertebrates highlights conservation priority.

# Key Visualizations

Species distribution by category (plants dominate; birds largest animal group).

At-risk proportions by category (mammals and birds at highest risk).

Observations per park (Yellowstone logs the most).

Heatmap of category × conservation status (quickly shows risk distribution).

Scatter: Observations vs. risk proportion (checks bias from survey effort).

# Requirements

Python ≥ 3.9

Packages: pandas, numpy, matplotlib, seaborn, scipy, statsmodels, jupyter

# Results & Takeaways

Conservation risk is not uniform: vertebrates (birds, mammals) show significantly higher risk than plants.

Observation counts vary by park, but species lists and risk proportions are identical across parks in this dataset.

Parks with higher observation effort (e.g., Yellowstone) log more at-risk species sightings.

The analysis framework can be extended to include time trends or geographic mapping if additional data are integrated.

# Next Steps

Incorporate geospatial park boundaries for risk heatmaps.

Explore temporal changes if observation data includes timestamps.

Normalize observation effort by visitor data or survey effort.

# License

This project is open source and available under the MIT License.

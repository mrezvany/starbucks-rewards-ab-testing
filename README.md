# Starbucks Rewards Offer Experiment: A/B Testing & Causal Inference

A case study analyzing whether **Buy-One-Get-One (BOGO)** and
**Discount** offers generate different spending lifts across customer
segments using data from a randomized Starbucks Rewards experiment.

**Authors:** Mitra Rezvany & Sruthi Papanasa

------------------------------------------------------------------------

## Project Overview

This project evaluates the causal impact of BOGO and Discount
promotional offers on customer spending using a randomized A/B
experiment. Beyond estimating average treatment effects, the analysis
investigates **why** each offer performs differently by examining
customer funnel behavior, heterogeneous treatment effects across income
groups, offer difficulty relative to income, and return on investment
(ROI).

The project was completed in **Python** using **Quarto** to produce a
reproducible technical report combining code, visualizations,
statistical analyses, and business recommendations.

------------------------------------------------------------------------

## Research Question

> Do BOGO and Discount offers generate different spending lifts across
> customer segments, and does offer effectiveness depend on funnel
> drop-off and income-relative spend thresholds?

------------------------------------------------------------------------

## Dataset

**Source:** Simulated Starbucks Rewards Capstone Dataset

-   17,000 customers
-   59,980 customer events
-   12,630 customers in the primary analysis sample
-   30-day experimental window

The repository includes all three linked datasets:

-   `profile.csv`
-   `portfolio.csv`
-   `transcript.csv`

------------------------------------------------------------------------

## Methods

The project treats the data as a randomized controlled experiment and
includes:

-   Average Treatment Effect (ATE) estimation
-   Offer funnel decomposition
-   Heterogeneous treatment effects by income quartile
-   Difficulty-to-income threshold analysis
-   ROI and break-even analysis
-   Robustness checks using winsorized spending and covariate balance

------------------------------------------------------------------------

## Key Findings

-   Both BOGO and Discount offers produced statistically significant
    increases in customer spending relative to the control group.
-   Discount offers achieved stronger conversion through the promotional
    funnel.
-   BOGO offers generated larger spending lifts among higher-income
    customers.
-   Offer completion declined as spending thresholds became larger
    relative to customer income.
-   Both promotional strategies produced positive ROI under observed
    completion rates.

------------------------------------------------------------------------

## Repository Structure

``` text
.
├── README.md
├── ab_test_analysis.qmd          # Quarto source code (Python)
├── AB_Test_Report.pdf            # Technical report
├── Presentation.pdf              # Final presentation slides
├── Project_Presentation.mp4      # Recorded project presentation
└── starbucks_data/
    ├── portfolio.csv
    ├── profile.csv
    └── transcript.csv
```

------------------------------------------------------------------------

## Technologies

-   Python
-   Quarto
-   pandas
-   NumPy
-   matplotlib
-   SciPy

------------------------------------------------------------------------

## Reproducing the Analysis

1.  Open `ab_test_analysis.qmd` in VS Code or another editor with Quarto
    installed.
2.  Install the required Python packages.
3.  Render the Quarto document to reproduce all analyses, figures,
    tables, and conclusions.

------------------------------------------------------------------------

## Skills Demonstrated

-   Experimental Design
-   A/B Testing
-   Causal Inference
-   Statistical Analysis
-   Customer Analytics
-   Business Experimentation
-   Data Visualization
-   Python
-   Quarto

------------------------------------------------------------------------

## Repository Contents

  -----------------------------------------------------------------------------
  File                         Description
  ---------------------------- ------------------------------------------------
  `ab_test_analysis.qmd`       Complete analysis and visualization code

  `AB_Test_Report.pdf`         Technical report describing methodology and
                               findings

  `Presentation.pdf`           Executive presentation summarizing the project

  `Project_Presentation.mp4`   Recorded walkthrough of the project

  `starbucks_data/`            Raw datasets used throughout the analysis
  
  -----------------------------------------------------------------------------

------------------------------------------------------------------------

## Notes

This project was completed as part of the University of California, San
Diego M.S. in Data Science program using a simulated Starbucks Rewards
dataset. The repository contains the complete source code, datasets,
report, presentation, and recorded presentation needed to understand and
reproduce the analysis.

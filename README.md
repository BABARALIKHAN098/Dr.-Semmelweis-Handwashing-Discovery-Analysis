# Dr. Semmelweis Handwashing Discovery Analysis

This project re-creates Dr. Ignaz Semmelweis's groundbreaking analysis of the importance of handwashing in preventing childbed fever.  You will step into the shoes of Dr. Semmelweis and analyze the same historical data from the Vienna General Hospital collected between 1841 and 1849.

## Project Overview

In the mid-19th century, Dr. Semmelweis noticed a disturbing difference in mortality rates between two maternity clinics at the Vienna General Hospital.  Through data analysis, he identified that handwashing could drastically reduce the incidence of puerperal fever (childbed fever).

This notebook guides you through the process of:
*   Loading and exploring the historical dataset.
*   Visualizing trends in births and deaths over time.
*   Comparing mortality rates between different clinics.
*   Analyzing the impact of mandatory handwashing (implemented in June 1847).
*   Using statistical tests (t-test) to validate the significance of the results.

## Files

*   `Dr_Semmelweis_Handwashing_Discovery.ipynb`: The Jupyter Notebook containing the analysis and coding challenges.
*   `annual_deaths_by_clinic.csv`: Annual data on births and deaths for the two clinics.
*   `monthly_deaths.csv`: Monthly data on births and deaths.

## Libraries Used

The analysis uses the following Python libraries:
*   **Pandas**: For data manipulation and analysis.
*   **NumPy**: For numerical operations.
*   **Matplotlib** & **Seaborn**: For static data visualization.
*   **Plotly**: For interactive visualizations.
*   **SciPy**: For statistical testing (t-test).

## How to Run

1.  Ensure you have Python installed.
2.  Install the required libraries:
    ```bash
    pip install pandas numpy matplotlib seaborn plotly scipy notebook
    ```
3.  Launch Jupyter Notebook:
    ```bash
    jupyter notebook
    ```
4.  Open `Dr_Semmelweis_Handwashing_Discovery.ipynb` and run the cells.

## Acknowledgements

This analysis is based on historical data used to demonstrate the importance of data-driven medicine.

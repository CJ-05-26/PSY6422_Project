# PSY6422_Project

## Suicide Rates Across Age Groups in England and Wales: 2020 to 2025

## Overview

This project analyses the suicide rates measured in England and Wales from 2020 to 2025 to visualise what age group or groups are currently most at risk of suicide in the hope to shed light on where increased mental health support is needed. The project is written in R using Quarto to produce a reproducible, self-contained HTML report.

Live Website: <https://cj-05-26.github.io/PSY6422_Project/>

## Key Features

- Data wrangling

- Documentation of the coding and visualisation process

- Visualisations created using ggplot2 and plotly

- Summary of findings

## Repository Structure

RAW Data: data.xlsx

Rendered Output File: index.html

Quarto Document containing documentation and code: index.qmd

## Prerequisites

To reproduce this analysis, you will need R and R studio installed. If you wish to reproduce the whole project you will need to ensure quarto is downloaded and integrated into R.

### Library Packages

To run the analysis you will need the packages listed below installed into R.

```{r}
install.packages("tidyverse")
install.packages("dplyr")
install.packages("readxl")
install.packages("plotly")
```

### Data Origin

From the statistical bulletin ["Suicides in England and Wales: 1981 to 2025"](https://www.ons.gov.uk/peoplepopulationandcommunity/birthsdeathsandmarriages/deaths/bulletins/suicidesintheunitedkingdom/1981to2025) from the Office for National Statistics. Data was downloaded from the section titled "6. Suicide registrations by age".

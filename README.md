# PSY6422_Project

## Suicide Rates Across Age Groups in England and Wales: 2020 to 2025

## Overview

This project analyses the suicide rates measured in England and Wales from 2020 to 2025 to visualise what age group or groups are currently most at risk of suicide in England and Wales in the hope to shed light on who may needs increased mental health support. The project is written in R using Quarto to produce a reproducible, self-contained HTML report.

## Key Features

- Data wrangling

- Visualisations created using ggplot2 and plotly

- Summary of findings

## Repository Structure

RAW Data: data.xlsx

Project HTML: index.html

Project Quarto Document: index.qmd

## Prerequisites

To reproduce this analysis, you will need R and R studio installed. If you wish to produce the whole project you will need to ensure quarto is downloaded and integrated into R.

### Library Packages

To run the analysis you will need the packages listed below installed into R.

```{r}
#| eval: false
#| message: false
#| warning: false
install.packages("tidyverse")
install.packages("dplyr")
install.packages("readxl")
install.packages("plotly")
```

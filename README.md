# Data Visualization of the 2016 U.S. Election Polling Data

STA 4320 – Techniques of Data Analysis · Project 1
Axel-Amadou-Daniel Analytics Group (AADG)

## Overview

A retrospective analysis of 2016 U.S. presidential polling data (FiveThirtyEight dataset),
commissioned to answer one question: the polls showed Clinton winning, so what happened?
The report investigates the key moments that shifted voter sentiment, the reliability of
individual pollsters, and why the polling-based forecasts failed to predict Trump's win.

## Methods

- Exploratory data analysis and visualization of raw vs. adjusted poll percentages
- Time-series tracking of undecided/third-party voter share
- State-level polling margin analysis in key swing states (Michigan, Pennsylvania,
  Wisconsin, Florida, Ohio, North Carolina)
- Comparison of likely-voter vs. registered-voter poll bias
- Pollster grade vs. accuracy analysis
- Overlay of major campaign events (conventions, debates, the Comey letter, etc.) on
  polling trend lines
- Post-election audit: identifying which states' late polls predicted the wrong winner
  and by how much

## Key Findings

- Undecided/third-party voter share grew through the summer and only collapsed in the
  final weeks of October, contrary to the typical pattern of shrinking as election day
  approaches.
- Registered-voters polls consistently understated the Clinton–Trump gap compared to
  likely-voters polls — the opposite of the historically expected pattern.
- Pollster grade was a poor predictor of accuracy; Trump was systematically underestimated
  by 4–6 percentage points on average through most of the campaign, and polling models
  applied a larger upward correction to Trump's numbers than to Clinton's, yet still fell
  short.
- Five battleground states (FL, MI, PA, NC, WI) had late polls that predicted the wrong
  winner, with Wisconsin and North Carolina showing the largest average margin errors.

## Tools

R (ggplot2 / tidyverse), data visualization, exploratory data analysis

## Repository Contents

- `report.pdf` — Full project report

## Team

Amadou Beydi Coulibaly, Axel Ndayiragije, Daniel Guo, Jalil Compaore

## Note

This was a group project completed as part of coursework. The analysis code (R scripts)
is not currently included in this repository.

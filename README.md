# MATH 4230 In-Class Assignment 1: Simple Linear Regression (Boston Housing)

  This repo contains our work for In-Class Assignment 1 in MATH 4230 (Applied Statistical Methods for Data Science) at California State University, Bakersfield. The goal is to practice the full simple linear regression (SLR) workflow by fitting three one-predictor models on the Boston Housing dataset and comparing them with an honest train/test evaluation. :contentReference[oaicite:0]{index=0}

## Project Goal
  Predict median home value (`medv`, in $1000s) using one predictor at a time, then compare models using Test MSE (lower is better). :contentReference[oaicite:1]{index=1}

## Data
  Dataset: `MASS::Boston` (Boston Housing).
  Response: `medv`
  Predictors (one per model): `rm`, `crim`, `lstat` :contentReference[oaicite:2]{index=2}

## Models and “Real Data” Lessons
  Model 1: `medv ~ rm` (baseline, mostly well-behaved assumptions)
  Model 2: `medv ~ crim` (outliers present, handled using training-only rule)
  Model 3: `medv ~ lstat` (assumptions violated, improved using a simple transformation) :contentReference[oaicite:3]{index=3}

## Evaluation Protocol
  Split: 70% training, 30% test (seed recorded for reproducibility).
  No data leakage: outlier rules and transformations were chosen using training data only.
  Main metric: Test MSE. Also reported: Training R² (for interpretation, not ranking). :contentReference[oaicite:4]{index=4}

## Key Results (Final Models)
  Model 1 (`rm`): Training R² = 0.491, Test MSE = 56.84917
  Model 2 (`crim`, cleaned): Training R² = 0.0793, Test MSE = 112.2664
    Outlier rule (train only): 1.5×IQR on `crim`, removed 52 training points, upper bound = 8.3674
  Model 3 (`log(lstat)`): Training R² = 0.6747397, Test MSE = 37.73945
    Transformation (train only): use `log(lstat)` to improve diagnostics
  Best by Test MSE: Model 3 (`lstat` with log transform). :contentReference[oaicite:5]{index=5}

## Repo Contents
  `presentation/` (final slides or exported PDF)
  `code/` (R script or RMarkdown used to fit models, make plots, and compute Test MSE)
  `figs/` (saved scatterplots and diagnostic plots used in the slides)
  `README.md` (this file) :contentReference[oaicite:6]{index=6}

## How to Run (R)
  1) Install/load packages: `MASS` (and any plotting packages you used).
  2) Run the analysis script or knit the RMarkdown file to reproduce splits, fits, diagnostics, and Test MSE.

  Example:
  ```r
  install.packages("MASS")
  source("code/ica1_slr.R")

Team

Ezequiel Andrade, Adrian Muro, Krrithik Ezhilarasan

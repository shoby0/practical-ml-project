# Practical Machine Learning – Course Project

## Overview
This repository contains the analysis for the **Coursera Practical Machine Learning**
course project. The goal is to predict the manner in which participants performed
barbell lifts (5 classes: A–E) using accelerometer data from belt, forearm, arm,
and dumbbell sensors.

## Files

| File | Description |
|------|-------------|
| `PracticalML_CourseProject.Rmd` | Main R Markdown source |
| `PracticalML_CourseProject.html` | Compiled HTML report (upload to gh-pages) |
| `run_analysis.R` | Helper script: installs packages + knits the Rmd |

## How to Reproduce

### Option A – RStudio (recommended)
1. Open `PracticalML_CourseProject.Rmd` in RStudio.
2. Click **Knit → Knit to HTML**.
3. Required packages are installed automatically on first run.

### Option B – Command line
```bash
Rscript run_analysis.R
```

## Data Sources
- Training: https://d396qusza40orc.cloudfront.net/predmachlearn/pml-training.csv
- Testing:  https://d396qusza40orc.cloudfront.net/predmachlearn/pml-testing.csv
- Original study: http://web.archive.org/web/20161224072740/http:/groupware.les.inf.puc-rio.br/har

## Results Summary
| Model | Validation Accuracy |
|-------|-------------------|
| Decision Tree | ~75 % |
| **Random Forest** | **> 99 %** |

**Estimated out-of-sample error: < 1 %**

## Citation
Velloso, E.; Bulling, A.; Gellersen, H.; Ugulino, W.; Fuks, H.
*Qualitative Activity Recognition of Weight Lifting Exercises.*
Proceedings of 4th International Conference in Cooperation with SIGCHI, 2013.

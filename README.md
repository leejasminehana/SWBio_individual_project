# SWBio individual project: Plant-pollinator interactions 
## Can flower morphology and flowering season be used to predict plant-pollinator interactions?

## Description of project 

This project uses supervised learning to train a model to predict the genera of bee visiting a flowering plant, based on five shape-related floral traits, and the time of year that the observation was made. 

## Description of the dataset 
The dataset contains 2,288 observations of bees, grouped into six genera, interacting with 53 flowering plant species in a Mediterranean ecosystem (Mt. Carmel National Park, Israel) from 2015-2016. 

The data is held in a ZIP file named *plant-pollinator-interactions_data.zip* in the same repository as my code [plant-pollinator repository] (https://github.com/leejasminehana/SWBio_individual_project.git). This dataset comes from the paper [**Floral Complexity Traits as Predictors of Plant-Bee Interactions in a Mediterranean Pollination Web** by Ornai and Keasar] (https://pmc.ncbi.nlm.nih.gov/articles/PMC7694153/#app1-plants-09-01432) (full reference at end of ReadMe). 

This ZIP file contains:
- The raw data 'raw_data.csv'
- Estimates of flower abundance counted at sampling sites 'flower_abundance.xlsx'
- Images of flowers to illustrate the seven categories of shape included in the data 'Fig. S1-7'

## Files and variables

For this code to run you will need **raw_data.csv**, which is in the [ZIP file] (https://github.com/leejasminehana/SWBio_individual_project/blob/main/plant_pollinator_interactions_data.zip). 

### Variables:
- Year: Year sample was taken 
- DaysInYear: Julian date sample was taken. This is a continuous day count starting from 1st January, where 2nd January is '2', 3rd January is '3', etc.
- Date: Date sample was taken in US format (mm/dd/yyyy)
- Site: Sampling site ID
- Plantspecies: Plant species that pollinator was observed interacting with. There are a total of 53 plant species observed in the dataset. You can see estimates of plant abundance in 'flower_abundance.xlsx' also in the ZIP. 
- Visitor: Genera of bee observed visiting the plant. The six genera are: *Hyaelus, Chelostoma, Halictus, Andrena, Apis and Anthophora*. 
- Shape: Shape of flower: bell, disk, disk-tube, flag, funnel, gullet, or head. See Figures S1-7 in ZIP for examples.  
- Depth: Depth of floral tube where high (>14mm), medium (4-13mm) and low (<3mm). 
- Symmetry: Symmetry of flower: radial or bilateral. 
- CorollaSegm: Corolla segmentation: segmented, partly segmented, or fused. 
- RepUnit: Reproductive unit: Single flower, head (dish-shaped inflorescence), or raceme (umbrella-shaped inflorescence). 

## Code and software requirements
Analysis was conducted in Python using the Google Colab interface. 
### Software requirements: 
1. Python
2. Required Python libraries are listed and loaded at the beginning of the script, and listed here:
- import pandas as pd
- import seaborn as sns
- import matplotlib.pyplot as plt
- import numpy as np
- import urllib.request
- import zipfile
- from sklearn.model_selection import train_test_split, cross_val_score
- from sklearn.tree import DecisionTreeClassifier, plot_tree
- from sklearn.metrics import accuracy_score, confusion_matrix, classification_report
- from sklearn.ensemble import RandomForestClassifier

### Code file: 
(SWBio_individual_assessment_plant_pollinator_interactions.ipynb) in repository. 

### Input files: 
(raw_data.csv). The beginning of the code downloads the [ZIP file] (https://github.com/leejasminehana/SWBio_individual_project/blob/main/plant_pollinator_interactions_data.zip) from this repository and extracts the csv. The raw data csv can also be downloaded directly from the ZIP in the repository. 

## Reproducing the analysis: 
(Code.ipynb) can be run in any interface that reads Python and does not have any known errors. 

### Expected output:
This code models a Decision Tree and Random Forest to predict bee genera from five shape-related floral traits and flowering season. First, a Decision Tree and Random Forest are modelled with shape-related floral traits as predictors only. Then, a final Decision Tree is modelled with Julian date as an added predictor. 

You should expect to produce the following from this code: 
1. Exploratory data including charts that plot:
-  number of observations in each category of morphological trait
-  number of observations per visitor
-  how visitor numbers change over the year
-  whether visitors prefere a specific type of trait

2. A Decision Tree, with depth optimised, using morphological traits as predictors. Code visualises a Decision Tree and confusion matrix.
3. A Random Forest using morphological traits as predictors. Code visualises a confusion matrix.
4. A classification report comparing the Decision Tree with the Random Forest.
5. Feature importance analysis of the two models.
6. A second Decision Tree using morphological traits *and* Julian date as predictors. Code visualises a Decision Tree and confusion matrix.
7. Cross-validation scores of the final Decision Tree model. 

### References
Original paper: Ornai, A., Keasar, T., 2020. Floral Complexity Traits as Predictors of Plant-Bee Interactions in a Mediterranean Pollination Web. Plants (Basel) 9, 1432. https://doi.org/10.3390/plants9111432<img width="468" height="34" alt="image" src="https://github.com/user-attachments/assets/6191dbe4-e4d8-4125-b366-c14a5d6c192f" />


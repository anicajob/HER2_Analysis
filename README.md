# Are CD44 and CD24 different in HER2-positive breast tumours?

Individual project - Introduction to Data Analysis in Python (SWBio DTP)
Anica

## About
In this project I used the METABRIC breast cancer data from cBioPortal to compare HER2-positive and HER2-negative tumours. I looked at the average levels of 10 genes, used a t-test to compare the stem cell markers CD44 and CD24, and ran a PCA on the 10 genes to study any clustering effects.

## Files
- her2_analysis.ipynb - my notebook with code, comments and results
- her2_analysis.py - same code as a Python script
- metabric_clean.csv - cleaned/filtered data used for the analysis (1974 tumours)
- data_clinical_sample.txt, data_clinical_patient.txt - clinical files from METABRIC, only needed for the data preparation part
- fig_bar.png, fig_ttest.png, fig_pca.png, fig_pca_ERBB2.png, fig_pca_ESR1.png - figures

## Install
Need Python 3 with pandas, matplotlib, seaborn, scipy and scikit-learn. These are already in Google Colab and Anaconda. 
If not:pip install pandas matplotlib seaborn scipy scikit-learn

## To run
I ran this in Google Colab. Upload all the files to the same folder and run all cells.
The data preparation part reads the big gene expression file directly from cBioPortal's GitHub, so it needs internet. If you want to skip this, start from "Data exploration", which only needs metabric_clean.csv.

## Results
- 1974 tumours (247 HER2-positive, 1727 HER2-negative)
- t-test: CD44 7.9 vs 8.19 (p = 4.5e-08), CD24 9.85 vs 8.76 (p = 4.1e-27)
- PCA: PC1 32%, PC2 21%
- the 5 figures listed above fig 1 A-E

## Data
METABRIC (Curtis et al. 2012; Pereira et al. 2016), from https://www.cbioportal.org/study/summary?id=brca_metabric

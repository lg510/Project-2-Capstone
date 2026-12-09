# Investigating ZMAT3 expression in response to loss of p53 function in Stomach Adenocarcinoma (STAD)

## Background

TP53 is a tumour suppressor gene which encodes p53 protein. p53 is involved in regulation of several cellular processes, including cell cycle arrest and apoptosis. Mutations in TP53 can result in loss of p53 function, altering expression of the target genes. This project uses data obtained from the Cancer Genome Atlas to investigate whether expression of ZMAT3 is affected by loss of p53 in human tumours. 

## Research Question

Does ZMAT3 expression respond to loss of p53 function in human tumours?

Gene of interest: ZMAT3
Cancer Type: Stomach adenocarcinoma (STAD)
Extension: Option A - TP53 deletion

## Notebooks

01 - Cohort Table
The phenotype data is cleaned by standardising values, handling missing data, and removing duplicate samples. The cleaned data is then used to produce a summary of the cohort, which includes the number of patients, tumour and normal samples, the median follow-up time, and the records of the deceased.

02 - p53 Analysis
The median expression of ZMAT3 is calculated across multiple cancer types. Statistical comparisons are then performed between tumour and normal samples, as well as between TP53-mutant and wild-type tumours using a Mann-Whitney U Test. A boxplot is produced to visualise the distribution of ZMAT3 expression across the three sample groups. The results of the analysis are returned in a dictionary.

03 - Extension A
The effect of TP53 copy-number deletion on ZMAT3 expression is investigated in TP53 wild-type tumours. A histogram is produced to visualise distribution of TP53 copy-number values and determine an alternative threshold for deletion. This is then analysed to identify whether the threshold selected originally affected the results.

## How to Run

Open notebooks in Google Colab and "Run All" cells to ensure everything is run in order and all libraries and data is imported first. Should be noted that "run all" in the extension may produce errors due to option b and c were not completed. 

## Testing and Validation

The functions produced were tested using provided checks, as well as two additional checks produced for the extension. All checks were passed. For example, these checks ensured duplicate sample IDs were removed, calculated statistical significance was consistent, all eligible TP53 wild-type tumours were account for, and increasing the copy-number threshold increased the number of deleted tumours.

## Conclusion

ZMAT3 expression was significantly lower in TP53-mutant STAD tumours compared with TP53 wild-type tumours (median difference = -0.727, p = 8.2 x 10^-13), which is consistent with ZMAT3 expression being positively regulated by p53. The extension analysis also demonstrated lower median ZMAT3 expression in TP53-deleted tumours, but the difference was smaller and not statistically significant. 

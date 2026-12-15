# Project-2-Gene-Assignment

**Project Question**
The project question is how does FOXm1 gene expression change in tumour tissue compared to normal tissue, and also between TP53 wild-type and mutant STAD tumours (stomach adenocarcinoma). TP53 is a tumour-suppressor gene which codes for the p53 protein, which can cause cell-cycle arrest or cell death to prevent cancer cells proliferating. When TP53 is mutated, p53 is lost, so there ithe "brake" on abnormal cell proliferation is lost or impaired, which can cause tumours. The investigation will allow us to see whether FOXM1 is a direct p53 target (switched on by p53) or a proliferation gene (normally switched off by p53). 

The data used in the analysis was real patient data, cancer samples were taken from TCGA, and normal tissue samples were taken from GTEx and was uploaded to the notebooks and read using .csv. 

**Running the notebooks**
Open the last commit of the project notebook1 in colab, make sure all the packages and references are loaded, and run all the cells in order. Move onto the other notebooks after the cells are executed with an output (notebook 2 and 3A), doing the same. 

**Main Finding**
FOXM1 expression is much higher in STAD tumour samples than normal tissue (median difference: 4.72, p > 1.09^-75), and also shows a modest significant increase in tp53 mutant tumours (median difference: 0.38, p < 0.000195) compared to tp53 wild-type tumours, which consistent with FOXM1 being a proliferation gene, being increased when p53 brake is lost.

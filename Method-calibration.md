# Overview
This page explains method calibration in detail to walk you through the process of selecting the optimal parameters for the GeneParliamentID pipeline.  

## Test dataset
Method calibration requires a set of test samples of known species identity, such as expert-identified specimens. We offer the following guidelines for assembling a good test dataset:
- Reflect the taxonomic diversity of species across the lineage of interest. This is to ensure that the method is calibrated for the entire lineage, including taxonomically challenging species. 
- Reflect different data qualities. This helps to identify minimum thresholds for data quality.
- Sufficient number of test samples. The more samples, the more reliable the method calibration will be. While we can't offer a definitive number, we found that approximately 100 samples can allow good insights into the effect of different calibration decisions.

## Input data
- Test dataset
  - Each gene containing multiple samples
- Reference dataset

## Calibration steps
1. Select the optimal alignment filtering thresholds
2. Calculate gene performance (percentage of correct identifications) following application of optimal alignment filters
3. Select optimal gene performance thresholds
4. Select threshold for minimum parliament size 
5. Estimate confidence of identification depending on the percentage of genes supporting the top identification

Welcome to the *GeneParliamentID* wiki! This page offers a broad overview of the GeneParliamentID (GPID) pipeline. 
For details on the following topics, please visit the dedicated wiki pages:
- [Setup](https://github.com/BenKuhnhaeuser/GPID/wiki/Setup)
- [Pipeline inputs](https://github.com/BenKuhnhaeuser/GPID/wiki/Pipeline-inputs)
- [Building a reference dataset](https://github.com/BenKuhnhaeuser/GPID/wiki/Reference-dataset)  
- [Method calibration](https://github.com/BenKuhnhaeuser/GPID/wiki/Method-calibration)
- [Interpretation of results](https://github.com/BenKuhnhaeuser/GPID/wiki/Interpretation)
- [Tutorial](https://github.com/BenKuhnhaeuser/GPID/wiki/Tutorial)

## Inputs
- A set of multipe genes for a sample of unknown identity  
- A reference data set containing the same genes for the lineage of interest  
- Calibration files to set pipeline parameters  
- Optional: Classification file that specifies user-defined groups of closely related species  
  
For detailed instructions, see [Pipeline inputs](https://github.com/BenKuhnhaeuser/GPID/wiki/Pipeline-inputs).

## Key pipeline steps
1. Select genes with performance of species identification above user-defined threshold
2. Align each gene against reference, select top match based on highest Bit-score
3. Remove low-confidence matches that don't meet the user-defined alignment filtering thresholds
4. Summarise all remaining identifications to the **Gene Parliament**
5. Flag the sample as data-deficient if the number of genes (parliament size) is below the user-defined threshold
6. Select identification with most support as the top identification
7. Evaluate confidence in the top identification based on the percentage of genes supporting this identification
<img width="500" alt="GeneParliamentID pipeline" src="https://github.com/user-attachments/assets/7b5f089e-7c95-43a4-9bc3-fb5f7afa9ed1" />

## Outputs
The pipeline produces three output files:  
- Table of Gene Parliament
- Visualisation of Gene Parliament
- Table of top identification  
  
For interpretation of these outputs, see [Interpretation of results](https://github.com/BenKuhnhaeuser/GPID/wiki/Interpretation).  
  
Example outputs of identification of a mahogany timber sample are given below.  
 
### Table of the Gene Parliament 
File `<Sample1>_gpid.csv`:  
  
| Rank | Identification | Species Group | Support (%) | Support (count) |
|------|----------------|---------------|-------------|-----------------|
|1|*Entandrophragma angolense*|*Entandrophragma*|75.82|138|
|2|*Entandrophragma excelsum*|*Entandrophragma*|16.48|30|
|3|*Entandrophragma delevoyi*|*Entandrophragma*|3.85|7|
|4|*Entandrophragma congoense*|*Entandrophragma*|2.75|5
|5|*Khaya ivorensis*|*Khaya*|0.55|1|
|5|*Swietenia humilis*|*Swietenia*|0.55|1|

### Visualisation of the Gene Parliament
File `<Sample1>_gpid.pdf`:  
  
<img width="800" alt="Entandrophragma_angolense_CQL_EA9_geneparliament" src="https://github.com/user-attachments/assets/55f1da3a-6ba0-4b60-b796-15fea08508d1" />

### Table of top identification
The top identification is the species supported by the largest proportion of genes in the Gene Parliament. The table includes a data check and confidence estimate. The data check is a test whether the user-definied minimum parliament size is met. The confidence estimate is based on the support for the top identification and method calibration using a set of test samples.    
- Probability correct: correct identification to species
- Probability close: correct identification to user-defined species group
- Probability wrong: incorrect identification 

File `<Sample1>_topid.csv`:  
  
|Rank|Identification|Species Group|Support (%)|Support (count)|Parliament size (count)|Data check|Probabilty correct (%)|Probability close (%)|Probability wrong (%)| 
|----|--------------|-------------|-----------|---------------|-----------------------|----------|------------------|-----------------|-----------------|
|1|*Entandrophragma angolense*|*Entandrophragma*|75.82|138|182|PASS|100|0|0|


## Method calibration
To identify the optimal pipeline parameters for a given lineage, we strongly recommend conducting [method calibration](https://github.com/BenKuhnhaeuser/GPID/wiki/Method-calibration) using the provided script. **Method calibration also requires a set of test samples of known identity.** The calibration script helps you to select the optimal parameters that balance accuracy of identification against retrievability of samples. 

Method calibration includes the following steps:
1. Select the optimal alignment filtering thresholds
2. Calculate gene performance (percentage of correct identifications) following application of optimal alignment filters
3. Select optimal gene performance threshold
4. Select minimum parliament size threshold 
5. Estimate confidence of identification depending on the percentage of genes supporting the top identification


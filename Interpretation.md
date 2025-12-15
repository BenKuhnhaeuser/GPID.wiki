This page will guide you through interpretation of the identification results retrieved using the GeneParliamentID pipeline.

# The Gene Parliament
The GeneParliamentID pipeline summarises all individual gene identifications in a **Gene Parliament**, which represents the percentage of genes supporting all competing identifications. The Gene Parliament is presented both as a table and as a figure.

## Gene Parliament table
Example file `Sample_1_gpid.csv`:  
  
| Sample | Rank | Identification | Species Group | Support (%) | Support (count) | Parliament size (count) | Data check | ID correct (%) | ID close (%) |ID wrong (%)| 
|------|----------------|---------------|-------------|-----------------|-----------------------|----------|--------------|------------|------------|-|
|Sample_1|1|*Species G*|Group B|75.82|138|182|PASS|100|0|0|
|Sample_1|2|*Species T*|Group B|16.48|30|182|PASS|
|Sample_1|3|*Species F*|Group B|3.85|7|182|PASS|
|Sample_1|4|*Species A*|Group B|2.75|5|182|PASS|
|Sample_1|5|*Species R*|Group A|0.55|1|182|PASS|
|Sample_1|5|*Species B*|Group C|0.55|1|182|PASS|
  
**Definition of variables in the Gene Parliament table**
- `Sample`: Sample identified using GeneParliamentID
- `Rank`: Ranking of identification, sorted by percentage of support
- `Identification`: Species-level identification 
- `Species group`: Species group to which the identification belongs (if species group have been specified)
- `Support (%)`: Percentage of genes supporting the identification
- `Support (count)`: Number of genes supporting the identification
- `Parliament size (count)`: Number of genes in the Gene Parliament
- `Data check`: Test whether the user-defined minimum parliament size threshold is met.
  - `PASS` if the threshold is met 
  - `FAIL` if the threshold is not met, i.e. if there is insufficent data for reliable identification. The fields `ID correct (%)`, `ID close (%)` and `ID wrong (%)` display `NA` in this case.  
  
The identification supported by most genes is the **top identification**. For the top identification only, the probabilities of the identification being `correct`, `close` or `wrong` are given based on the percentage of genes supporting the identification, which was established using a test dataset (see [Method calibration](https://github.com/BenKuhnhaeuser/GPID/wiki/Method-calibration#4-estimate-confidence-in-identification)):
- `ID correct (%)`: Probability that the top identification is `correct`, i.e. correct to species level
- `ID close (%)`: Probability that the top identification is `close`, i.e. correct to species group (if provided)
- `ID wrong (%)`: Probability that the top identification is `wrong`, i.e. neither correct to species nor to species group

## Gene Parliament figure
For more intuitive interpretation, the Gene Parliament is also represented as a type of bar chart termed a "lollipop plot":
  
Example file `Sample_1_gpid.pdf`:  
<img width="800" alt="Entandrophragma_angolense_CQL_EA9_geneparliament" src="https://github.com/user-attachments/assets/55f1da3a-6ba0-4b60-b796-15fea08508d1" />

**Interpretation of the Gene Parliament plot:**
- Each identification is represented as a horizontal line
- The length of the line representing the percentage of genes supporting the identification
- To aid interpretation, the circle at the tip of the "lollipop" is coloured depending on the species group (if specified) 
- Next to each the lollipop tip, the following information is provided:
  - Species identification
  - Species group (if specified)
  - Number of genes supporting identification
  - Percentage of genes supporting identification
- The parliament size, i.e. the number of genes in the Gene Parliament, is displayed on top of the plot

# Identification scenarios
There are three commonly encountered scenarios of identification using GeneParliamentID:
1. One single identification supported by most genes
2. Multiple competing identifications with similar support
3. Insufficient data

##  1. One single identification supported by most genes
Characteristics:
- A clear majority of genes supports one single identification
- Data check passed  

**Simplified example:**
  
| Identification | Support (%) | Support (count) | Parliament size (count) | Data check | ID correct (%) | ID close (%) |ID wrong (%)| 
| --- | --- | --- | --- | --- | --- | --- | --- | 
| *Species V* | 51.46 | 194 | 377 | PASS | 97 | 3 | 0 |
| *Species C* | 12.47 | 47 |
| *Species R* | 9.28 | 35 |
| *Species M* | 2.65 | 10 |
| *Species D* | 1.86 | 7 |

**Interpretation:**
The identification as *Species V* is supported by 51.46% of the Gene Parliament, i.e. 194 genes. The next most supported identification, *Species C*

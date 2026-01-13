Welcome to the **GeneParliamentID** wiki!  
  
This page provides links to the wiki contents and provides an overview of the GeneParliamentID (GPID) pipeline.  
  
# Wiki contents
For details on the following topics, please visit the dedicated wiki pages:
- [Setup](https://github.com/BenKuhnhaeuser/GPID/wiki/Setup)
- [Pipeline parameters](https://github.com/BenKuhnhaeuser/GPID/wiki/Pipeline-parameters)
- [Interpretation](https://github.com/BenKuhnhaeuser/GPID/wiki/Interpretation)  
- [Method calibration](https://github.com/BenKuhnhaeuser/GPID/wiki/Method-calibration)  
- [Tutorial](https://github.com/BenKuhnhaeuser/GPID/wiki/Tutorial)

## Pipeline overview
The key steps of the GeneParliamentID pipeline are:
1. Select genes with performance of species identification above user-defined threshold
2. **Align each gene** against reference, select top match based on highest Bit-score
3. Remove low-confidence matches that don't meet the user-defined alignment filtering thresholds
4. Summarise the number of genes supporting each identification to the **Gene Parliament**
5. Flag the sample as data-deficient if the number of genes (parliament size) is below the user-defined threshold
6. Select identification with most support as the **top identification**
7. Evaluate confidence in the top identification based on the percentage of genes supporting this identification  
<img width="800" alt="GeneParliamentID pipeline" src="https://github.com/user-attachments/assets/57cf5a9f-b1e0-46da-85ba-d020ff2c93a6" />  

For a worked example using test data, see the [Tutorial](https://github.com/BenKuhnhaeuser/GPID/wiki/Tutorial).
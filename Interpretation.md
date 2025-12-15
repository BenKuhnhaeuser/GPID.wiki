This page will guide you through interpretation of the identification results retrieved using the GeneParliamentID pipeline.

For each sample, the pipeline produces a **Gene Parliament** that represents the percentage of genes supporting all competing identifications: 
  
| Sample | Rank | Identification | Species Group | Support (%) | Support (count) |Parliament size (count)| Data check | ID correct (%) | ID close (%) |ID wrong (%)| 
|------|----------------|---------------|-------------|-----------------|-----------------------|----------|--------------|------------|------------|-|
|Sample_1|1|*Species G*|Group B|75.82|138|182|PASS|100|0|0|
|Sample_1|2|*Species T*|Group B|16.48|30|182|PASS
|Sample_1|3|*Species F*|Group A|3.85|7|182|PASS
  
## Definition of variables in the Gene Parliament table
- `Sample`: Sample to be identified
- `Rank`: Ranking of identification, sorted by percentage of support
- `Identification`: Species-level identification 
- `Species group`: Species group to which the identification belongs (if species group have been specified)
- `Support (%)`: Percentage of genes supporting the identification
- `Support (count)`: Number of genes supporting the identification
- `Parliament size (count)`: Number of genes in the Gene Parliament
- `Data check`: Test whether the user-defined minimum parliament size threshold is met.
  - `PASS` if the threshold is met 
  - `FAIL` if the threshold is not met. In this case, there is insufficent data for reliable identification. The fields `ID correct (%)`, `ID close (%)` and `ID wrong (%)` display `NA` in this case.  
  
The identification supported by most genes is designated the **top identification**. For the top identification, the following additional variables are given:
- `ID correct (%)`: Probability that the top identification is `correct`, i.e. correct to species level (top identification only)
- `ID close (%)`: Probability that the top identification is `close`, i.e. correct to species group, if provided)
- `ID wrong (%)`: Probability that the top identification is `wrong`, i.e. neither correct to species nor to species group)



The Gene Parliament is both produced as a table, and for more intuitive interpretation, as a type of bar chart termed a lollipop plot.
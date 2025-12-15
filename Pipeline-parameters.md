This page explains all pipeline inputs in detail.  
## Overview
GeneParliamentID takes the following input parameters:  
  
**Required arguments:**  
Test sample and reference database:  
`-s` / `--sample`: Directory containing multipe genes for a sample of unknown identity  
`-r` / `--reference`: Directory with corresponding reference databases of each gene for lineage of interest  

Calibration files to set pipeline parameters:  
`-p` / `--performance`: Gene performance (percentage of correctly identified test samples for each gene)  
`-t` / `--thresholds`: Filtering thresholds  
`-c` / `--confidence`: Confidence estimates depending on gene support  

**Optional argument:**  
`-g` / `--grouping`: User-defined groups of closely related species  


  
## Test sample `-s` / `--sample`
Directory containing multiple unaligned genes for the sample to be identified.  
Gene sequences can be retrieved, for example, from raw targeted sequence capture data using [HybPiper](https://github.com/mossmatters/HybPiper) or [CAPTUS](https://github.com/edgardomortiz/Captus).     
  
**Requirements:**  
- Gene sequences need to be unaligned and in `.FNA` format
- Gene names need to match the gene names in the reference dataset.  
- Sample names in each file need to be identical.  

**Example contents of test sample directory**   
Gene1.FNA:
```
>Sample1
TTGGGAGAAAGGCTGCTGTGGCAGCATGTGGGTGATTATGAGGGTTCAAGAGGGAAAAAT
GGGGATATTAAGATGTTGGTTGCCACGCAGAGGTCGGGGACTGCTGCTGATAAAGTGTTT
GCCTTTTGTGTTATGGTCAGGGATAATCCCGCGGCCAATTTGAGGTCGCTAGTTGCGCTT
```
Gene2.FNA:
```
>Sample1
AAAACAAAGCAGCCCGATATTGTAAAAGCAGGTGACCCGGTTCTGCATGAACCGGCAGGA
```
Gene3.FNA:  
```
>Sample1
AATTACGACCCGAATCTTAGACCGCAAGAGAAGGCGGTGGAGTATGTGCGGGCTCTTACT
GCGGCCAAATTAGAGAAGATTTTTGCAAGACCGTTTATTGGAGCAATGGATGGTCATAGA
```

## Reference dataset `-r` / `--reference`
Directory containing gene sequences for representative samples of the lineage of interest.  
Gene sequences can be retrieved, for example, from raw targeted sequence capture data using [HybPiper](https://github.com/mossmatters/HybPiper) or [CAPTUS](https://github.com/edgardomortiz/Captus).  
  
**Requirements:**  
- Gene sequences need to be unaligned and in `.FNA` format
- Sample names in each file need to be identical.  
- Each reference sample name needs to start with genus and species name `<Genus>_<species>`, followed by a unique identifier for the sample.
- Use underscores `_` as separators in the reference sample names

**Example contents of reference directory**   
Gene1.FNA:
```
>Entandrophragma_angolense_CQL_22
CTCCCATATAGGGGTGCTTGGTTGTGGGTGGGTTCTGAGATGATTCATTTAATGGAACTT
CCAAATCCAGATCCCTTAACTGGACGACCGGCACATGGTGGTCGAGATCGTCATACTTGT
ATTGCGATTCGAGATGTGTCTAAACTCAAAATAATCCTTGATAAAGCAGGTATTCCTTAC
>Entandrophragma_bussei_CQL_EB42
CTCCCATATAGGGGTGCTTGGTTGTGGGTGGGTTCTGAGATGATTCATTTAATGGAACTT
CCAAATCCAGACCCCTTAACTGGACGACCGGCACATGGTGGTCGAGATCGTCATACTTGT
ATTGCGATTCGAGATGTGTCTAAACTCAAAATAATCCTTGATAAAGCAGGTATTCCTTAC
>Entandrophragma_candollei_CQL_13
CTTCCGTATAGGGGTGCTTGGTTGTGGGTGGGTTCTGAGATGATTCATTTAATGGAACTT
CCAAATCCAGACCCCTTAACGGGACGACCGGCACATGGTGGTCGAGATCGTCATACTTGT
ATTGCGATTCGAGATGTGTCTAAACTGAAAATAATCCTTGACAAAGCAGGTGTTCCTTAC
```  

Gene2.FNA:  
```
>Entandrophragma_angolense_CQL_22
GTTGGGGATCTACACGGAGACCTTGATCAAGCGAGATGTGCACTTGAGATTGCTGGTGTC
>Entandrophragma_bussei_CQL_EB42
GTTGGGGATCTACACGGAGACCTTGATCAAGCGAGATGTGCACTTGAGATTGCTGGTGTC
>Entandrophragma_candollei_CQL_13
GCTGGGGATCTACATGGAGACCTTGATCAAGCAAGATGTGCACTTGAGATTGCTGGTGTC
```  

Gene3.FNA:  
```
>Entandrophragma_angolense_CQL_22
GAATCTCAAGGATTAACATCTCGACGATTGTGTCTTACATGTATATGTTCAACTCTAGCT
CTGATTAACAGTTCCGGCACGTTGGTTTCTGTACAAAAGGCAATTGCTTTGGAAGGAAAA
>Entandrophragma_bussei_CQL_EB42
GATATGTGTGGTGGTACAGGAAAATGGAAAGCTCTCAACAGAAAACGTGCTAAAGATGTT
TACGAGTTTACAGAATGTCCAAATTGTTATGGTCGTGGGAAACTTGTGTGTCCGGTTTGC
>Entandrophragma_candollei_CQL_13
GAATCTCAGATATCAACATCTCGCCGTTGGTGCCTTACGTGTATACTTACATGTATATGT
TCAACTCTAGCTCTGATTAACAGTTCCGGCACATTGGTTTCTGTACAAAAGGCAATTGCT
```  

## Gene performance `-p` / `--performance`
File detailing gene performance, i.e. the percentage of correctly identified test samples, for all genes that were retrieved.  
This file is automatically produced during [Method calibration](https://github.com/BenKuhnhaeuser/GPID/wiki/Method-calibration), with the file name `calibration_gene_performance.csv`. 

**Requirements:**  
- Comma-separated `.csv` file
- First column contains gene name, exactly as in the test and reference samples, e.g. `Gene1`
- Second column contains gene performance as a percentage, e.g. `58.82`
  
**Example performance file**  
File `calibration_gene_performance.csv`:
  
|gene|performance|
|----|-----------|
|Gene1|88.89|
|Gene2|45.16|
|Gene3|62.96|
  

## Filtering thresholds `-t` / `--thresholds`  
File containing thresholds for gene performance, alignment filtering and parliament size.  
This file is automatically produced during [Method calibration](https://github.com/BenKuhnhaeuser/GPID/wiki/Method-calibration), with the file name `calibration_filtering_thresholds.csv`.
  
**Requirements:**  
- Comma-separated `.csv` file
- First row contains variable names
- Second row contains variable thresholds
  
**Example thresholds file**  
File `calibration_filtering_thresholds.csv`:
    
|simimilarity|length|gap|mismatch|evalue|bitscore|gene_performance|parliament_size|
|-|-|-|-|-|-|-|-|
|98|100|1|5|1e-60|200|30|10|


## Confidence estimates `-c` / `--confidence`
File containing confidence estimates depending on the percentage of genes supporting the identification.  
This file is automatically produced during [Method calibration](https://github.com/BenKuhnhaeuser/GPID/wiki/Method-calibration), with the file name `calibration_confidence_support.csv`.
  
**Requirements:**  
- Comma-separated `.csv` file
- First column contains the range of percentage of support
- Columns two to four contain the probability of the identification being `correct`, `close` or `wrong` for this range
  - `correct`: correct identification to species
  - `close`: correct identification to species group
  - `wrong`: incorrect identification to both species and species group

**Example confidence file**  
File `calibration_confidence_support.csv`:  

|support|correct|close|wrong|
|-------|-------|-----|-----|
|[0,20]|0|0|100|
|(20,40]|78.57|21.43|0|
|(40,60]|82.14|17.86|0|
|(60,80]|100|0|0|
|(80,100]|100|0|0|
  

## Species groups `-g` / `--groups` (optional)
File specifying for each species to which user-defined group of closely species it belongs, such as species complex or genus.

**Requirements:**  
- Comma-separated `.csv` file
- Each row corresponds to a reference species and the corresponding species group
- First column contains genus and species name
  - Use underscores `_` as separator
  - Spelling needs to be exactly as for the reference species
- Second column contains name of species group

**Example species group file**  
File `species_groups.csv`:  
  
|genus_species|species_group|
|-|-|
|Entandrophragma_angolense|Group_A|
|Entandrophragma_congoense|Group_A|
|Entandrophragma_bussei|Group_B|
|Entandrophragma_candollei|Group_B|
|Entandrophragma_delevoyi|Group_B|














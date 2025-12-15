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
Directory containing multiple unaligned genes for the sample to be identified. Gene sequences can be retrieved from raw sequence data for example using [HybPiper](https://github.com/mossmatters/HybPiper) or [CAPTUS](https://github.com/edgardomortiz/Captus).     
  
**Requirements:**  
- Gene sequences need to be unaligned and in `.FNA` format
- The gene names of the test sample need to match the gene names in the reference database.  
- The sample names in each file need to be identical.  

### Example 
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
GAAGTTAACCCGGATGAAATCGGGTCGGAGAGGATACAGAAGATTATCGATGACATGGTT
GAAGTTATGAGGTCAGCTCCTGGTGTGGGGCTTGCTGCTCCTCAGATTGGAATCCCTTTA
CCACTAAATAATCTCCCAGAGACAAAAGATGGTTATTCCCTTTTACTTTTTTGGTATTAC
GAGGAATGCCTGAAGCAGAGGTATGAACGTTTTGTTTTGGCACTTGAGGAAGCATCAAGA
```
Gene3.FNA:  
```
>Sample1
AATTACGACCCGAATCTTAGACCGCAAGAGAAGGCGGTGGAGTATGTGCGGGCTCTTACT
GCGGCCAAATTAGAGAAGATTTTTGCAAGACCGTTTATTGGAGCAATGGATGGTCATAGA
```

  

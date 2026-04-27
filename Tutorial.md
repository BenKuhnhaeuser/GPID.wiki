This tutorial will guide you through sample identification using the GeneParliamentID pipeline, step by step.

# Preparations

## Installation
### Download repository
Options:
1. Download using the command line  
`git clone https://github.com/BenKuhnhaeuser/GPID.git`  
This will create a folder `GPID` with the repository contents.

2. Download manually by [clicking this link](https://github.com/BenKuhnhaeuser/GPID/archive/refs/heads/main.zip)  
This will download a folder `GPID-main.zip` with the repository contents.  
You need to extract the contents of the folder on your machine.
  
The downloaded repository contains the following directories and files:  
- `scripts`: directory containing all scripts used by GeneParliamentID
  - `gpid`: The main script, to be used with the command line
  - `parliament.R`: an R script that is called internally by `gpid`. This script cannot be used on its own.
  - `calibration.R`: an interactive R script for method calibration
- `templates`: directory containing templates of calibration and species groups files
- `example_data.tar.gz`: compressed directory containing example data for the tutorial
- `README.md`: instructions of the GitHub main page
- `LICENSE`: license file

### Extract example files
Options:
1. Using the command line:  
`tar -zxvf example_data.tar.gz`  

2. Manually by double-clicking on the file.

### Make scripts executable
First, navigate to the `scripts` folder.  
In the scripts folder, make the command line scripts executable using `chmod +x`:  

`chmod +x gpid parliament.R`

### Install dependencies
Install dependencies in new [conda](https://www.anaconda.com/docs/getting-started/miniconda/main) environment:  
`conda create --name gpid`  
`conda activate gpid`  
`conda install blast=2.17.0 r=4.5.0 r-optparse=1.7.5 r-dplyr=1.1.4 r-tidyr=1.3.1 r-strex=2.0.1 r-withr=3.0.2 r-ggplot2=4.0.0 r-rcolorbrewer=1.1_3 r-ggtext=0.1.2`  

## Example data explained
The extracted directory contains the following four folders:
### `samples` folder
Contains a folder for the test sample `CQL_2`, which in turn contains `.FNA` files with gene sequences for this sample.  

Example contents of two genes, `ANGIO353g4527` and `ANGIO353g4989`:

File `ANGIO353g4527.FNA`:
```
>CQL_2
TTGGTTATTGGTGGAGGGGGAAGGGAACATGCATGCTATGCTTTGAAGCGATCTCCCTCA
TGTGATGCTGTATTTTGTGCTCCCGGCAATGCGGGGATATCCAGCTCAGGGGATGCAACT
TGTGTCACAGACTTGGACATTTTAGATGGGGAAGCTGTGATCTCCTTCTGCCGCAAGTGG
```
File `ANGIO353g4989.FNA`:
```
>CQL_2
GGGAAAGCTCGTAGTGACATGACTGTGGAGGAAAGAATTGGTGCAGCAGACCGCAGAAAG
ATTGACGGAAATGCCTTCTTTAAGGAGGAGAAACTGGAAGAGGCCATGCAGCAGTATGAA
```

### `reference` folder
Contains `.FNA` files for the same genes, each with reference sequences for multiple species.  
The header line starts with `<Genus>_<species>`

Example content of the same two genes, `ANGIO353g4527` and `ANGIO353g4989`:

File `ANGIO353g4527.FNA`:
```
>Entandrophragma_angolense_CQL_22
AGGGTGGTTGTGTTGGTTATTGGTGGAGGGGGGAGGGAACATGCACTTTGTTATGCTTTG
AAGCGATCTTCCTCATGTGATGCTGTATTTTGTGCTCCTGGAAATGCGGGGATATCCAGC
TCAGGGGATGCAACTTGTATCACGGACCTAGACATTTTAGATGGGGAAGCTGTGATCTCC
>Entandrophragma_bussei_CQL_EB42
GAGAGGGTGGTTGTGTTGGTTATTGGTGGAGGGGGGAGGGAACATGCACTTTGCTATGCT
TTGAAGCGATCTCCCTCATGTGATGCTGTATTTTGTGCTCCCGGAAATGCGGGGATATCC
AGTTCAGGGGATGCAACTTGTATCATGGACCTAGACATTTTAGACGGGGAAGCTGTGATC
>Entandrophragma_candollei_CQL_13
AGGGTGGTTGTGTTGGTTATTGGTGGAGGGGGGAGGGAACATGCACTTTGCTATGCTTTG
AAGCGATCTCCCTCATGTGATGCTGTATTTTGTGCTCCTGGAAATGCGGGGATATCCAGC
TCAGGGGATGCAACTTGTATCACGGACCTAGACACTTTAGACGGGGAAGCTGTGATCTCC
```
File `ANGIO353g4989.FNA`:
```
>Entandrophragma_angolense_CQL_22
AAAGAAATGACTGGCTTGGCTATTGGTGTCTCAAGCATGAAGTCTGGTGAACATGCCCTG
TTACATGTGGGCTGGGAATTGGGTTATGGGAAAGAAGGAAGCTTCTCTTTCCCAAATGTG
>Entandrophragma_bussei_CQL_EB42
TTCCCAAATGTGCCTCCTATGGCAGACTTATTATACGAGGTTGTGCTTATTGGTTTTGAT
GAAACCAAAGAAGGGAAAGCTCGTAGCGACATGACTGTAGAGGAAAGGATTGGTGCAGCA
>Entandrophragma_candollei_CQL_13
AAAGAAATGACTGGCTTGGCTATTGGTGTCTCAAGCATGAAGTCTGGTGAACATGCCCTG
TTACATGTGGGCTGGGAATTGGGTTATGGGAAAGAAGGAAGCTTTTCTTTCCCAAATGTG
```

### `calibration` folder
This folder contains the three required calibration files.  
All calibration files were produced using the calibration script and a set of test samples of known identity, see [Method calibration](https://github.com/BenKuhnhaeuser/GPID/wiki/Method-calibration).
  
**File `calibration_gene_performance.csv`:**  
This file contains the gene performance for each gene (`id_correct_pct`), i.e. the percentage of test samples that were correctly identified to species.
  
|gene|id_correct_pct|
|----|-----------|
|ANGIO353g4471|56.67|
|ANGIO353g4527|65.22|
|ANGIO353g4691|65.11|
|ANGIO353g4724|85|
|ANGIO353g4744|47.56|
  
**File `calibration_filtering_thresholds.csv`:**  
This file contains the thresholds that were identified as optimal for the given lineage.
    
|simimilarity|length|gap|mismatch|evalue|bitscore|gene_performance|parliament_size|
|-|-|-|-|-|-|-|-|
|98|100|1|5|1e-60|200|30|10|
  
**File `calibration_confidence_support.csv`:**  
This file contains the probability of the top identification being correct, close or wrong, depending on the percentage of genes supporting the identification.   
For example, an identification supported by between 40 and 60% of genes has a probability of 82.14% of being `correct` (correct to species level), 17.86% of being `close` (correct to a user-defined group of closely related species), and 0% of being `wrong` (neither correct nor close).
  
|support|correct|close|wrong|
|-------|-------|-----|-----|
|[0,20]|0|0|100|
|(20,40]|78.57|21.43|0|
|(40,60]|82.14|17.86|0|
|(60,80]|100|0|0|
|(80,100]|100|0|0|

### `species_groups` folder
This optional file specifies for each species a user-defined group of closely related species. This could be at any taxonomic level, for example, family, genus, or based on an infrageneric classification. In this case, we specified the genera as our species groups.
  
File `species_groups.csv`:
  
|genus_species|species_group|
|-|-|
|Entandrophragma_angolense|Entandrophragma|
|Entandrophragma_congoense|Entandrophragma|
|Entandrophragma_bussei|Entandrophragma|
|Khaya_agboensis|Khaya|
|Khaya_nyasica|Khaya|

# Running GeneParliamentID
**Activate conda environment**  
`conda activate gpid`

**Export path to directory containing GeneParliamentID scripts**  
`export PATH=$PATH:/path/to/gpid/scripts`  
This allows to execute the scripts from any location.  
  
Notes:  
- Change `/path/to/gpid/scripts` to the actual path to the scripts directory on your machine
- This path will only be valid for the length of your session

**Conduct Method calibration**  
Before running GeneParliamentID for the first time, we strongly recommend conducting [Method calibration](https://github.com/BenKuhnhaeuser/GPID/wiki/Method-calibration) to increase and assess the accuracy of identification.  
This only needs to be conducted once for any lineage or dataset.  
  
**Run GeneParliamentID pipeline**  
To run the GeneParliamentID pipeline using the example data, execute the following command from the `example_data` directory:  
  
`gpid -i samples/CQL_2/ -r reference/ -g calibration/calibration_gene_performance.csv -t calibration/calibration_filtering_thresholds.csv -c calibration/calibration_confidence_support.csv -s species_groups/species_groups.csv`
  
This will generate the following files in the current directory:
- Gene Parliament table with all identifications:
  - `CQL_2_gpid.csv`
- Gene Parliament figure (in different formats) with top 10 identifications:
  - `CQL_2_gpid.jpg`
  - `CQL_2_gpid.pdf`
  - `CQL_2_gpid.svg` 
  
# Interpretation of results

## Gene Parliament figure
The Gene Parliament figure gives a quick overview of the top 10 identifications that were retrieved and their relative support.  

In this case, a clear majority of genes (45.1%) support the identification as *Entandrophragma angolense*, whilst *Entandrophragma excelsum* (18.85%) and *Entandrophragma congoense* (16.39%) also get sizeable support. Other species have almost negligible support, but all belong to the same genus *Entandrophragma*:  
    
<img width="800" alt="Gene Parliament CQL_2" src="https://github.com/user-attachments/assets/d3b1d9da-e18f-4507-bfb4-8ee523509d68" />

## Gene Parliament table  
To see all identifications that were retrieved, we can have a look at the Gene Parliament table. Importantly, the table contains for the top identification information on the probability of the identification being correct (correct to species level), close (correct to species group) or wrong (neither correct to species nor to species group). This probability is based on the percentage of genes supporting the top identification (`Support_pct`) and was obtained from the file `calibration_confidence_support.csv`, which was generated during method calibration using a test dataset.  

In this case, the table indicates a probability of 82.14% that the identification is `correct` to species level, and a further 17.86% (thus totaling 100%) that the identification is `close`, i.e. correct to species group (in this case genus). The probability that the identification is `wrong`, i.e. neither correct nor close, is estimated to be 0. Overall, we can be fully confident that the sample belongs to the genus *Entandrophragma*, and have high confidence that it was taken from the species *Entandrophragma_angolense*.  
  
| Sample | Rank | Identification | Species_group | Support_pct | Support_count | Parliament_size | Data_checks | ID_correct_pct | ID_close_pct |ID_wrong_pct|  
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | 
| CQL_2 | 1 | *Entandrophragma_angolense* | Entandrophragma | 45.08 | 55| 122 | PASSED | 82.14 | 17.86 | 0 |
| CQL_2 | 2 | *Entandrophragma_excelsum* | Entandrophragma | 18.85 | 23 |
| CQL_2 | 3 | *Entandrophragma_congoense* | Entandrophragma | 16.39 | 20 |
| ... |  |  |  |  |  |

For more details on how to interpret the Gene Parliament and different scenarios you might encounter, see [Interpretation](https://github.com/BenKuhnhaeuser/GPID/wiki/Interpretation).

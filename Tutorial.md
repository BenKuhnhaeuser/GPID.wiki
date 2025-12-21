This tutorial will guide you through sample identification using the GeneParliamentID pipeline, step by step.

# Preparations

## Installation
### GeneParliamentID scripts
Options:
1. Clone the repository (recommended)  
`git clone https://github.com/BenKuhnhaeuser/GPID.git`  
This option also downloads all example files and calibration file templates.

2. Download the scripts using the command line
`wget https://github.com/BenKuhnhaeuser/GPID/raw/refs/heads/main/scripts`   

3. Download the scripts manually by [clicking this link](https://github.com/BenKuhnhaeuser/GPID/raw/refs/heads/main/scripts).

### Dependencies
Install dependencies in new [conda](https://www.anaconda.com/docs/getting-started/miniconda/main) environment:  
`conda create --name gpid`  
`conda activate gpid`  
`conda install blast=2.17.0 r=4.5.0 r-optparse=1.7.5 r-dplyr=1.1.4 r-tidyr=1.3.1 r-strex=2.0.1 r-withr=3.0.2 r-ggplot2=4.0.0 r-rcolorbrewer=1.1_3 r-ggtext=0.1.2`  

## Download example data
### Download  
Options:
1. If you cloned the GitHub repository, the file `example_data.tar.gz` will already be in your repository

2. Using the command line:  
`wget https://github.com/BenKuhnhaeuser/GPID/raw/refs/heads/main/example_data.tar.gz`

2. Manually by [clicking this link](https://github.com/BenKuhnhaeuser/GPID/raw/refs/heads/main/example_data.tar.gz).  

### Unzip
Either using the command line:  
`tar -zxvf example_data.tar.gz`  

Or manually by double-clicking on the file.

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

### `calibrations` folder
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
`export PATH=$PATH:</path/to/gpid/scripts>`  
This allows to execute the scripts from any location.  
  
Notes:  
- Change `</path/to/gpid/scripts>` to the actual path on your machine
- Remember to omit the angle brackets, e.g. $PATH:/path/to/gpid/scripts
- Do not include the script itself in the path
- This path will only be valid for the length of your session
  
**Run GeneParliamentID**  
To run the GeneParliamentID pipeline using the example data, execute the following command from the `example_data` directory:  
  
`gpid -i samples/CQL_2/ -r reference/ -g calibration/calibration_gene_performance.csv -t calibration/calibration_filtering_thresholds.csv -c calibration/calibration_confidence_support.csv -s species_groups/species_groups.csv`
  
This will generate the following files in the current directory:
- Gene Parliament table:
  - `CQL_2_gpid.csv`
- Gene Parliament figure (in different formats):
  - `CQL_2_gpid.jpg`
  - `CQL_2_gpid.pdf`
  - `CQL_2_gpid.svg` 

For interpretation of the Gene Parliament results files, see [Interpretation](https://github.com/BenKuhnhaeuser/GPID/wiki/Interpretation).

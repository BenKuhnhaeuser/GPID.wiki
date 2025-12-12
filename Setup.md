This page contains instructions to setup the software environment for running the GeneParliamentID (GPID) pipeline.

## GeneParliamentID repository
Clone the GeneParliamentID repository from GitHub:  
`git clone https://github.com/BenKuhnhaeuser/GPID.git`  
  
This downloads:
- All scripts
  - `gpid.sh`: The main script
  - `parliament.r`: an R script called by `gpid.sh`
  - `calibration.r`: an R script for method calibration
- Example data
  - Test data
  - Reference databases
- Calibration file templates with default values

## Dependencies
### List of dependencies
GeneParliamentID requires BLAST, R, and several R packages. It is verified to work with the indicated versions.  
- BLAST 2.17.0
- R 4.5.0
- R packages:
  - optparse 1.7.5
  - dplyr 1.1.4
  - tidyr 1.3.1
  - strex 2.0.1
  - withr 3.0.2
  - ggplot2 4.0.0
  - RColorBrewer 1.1_3
  - ggtext 0.1.2

### Installation of dependencies
We recommend installation of all dependencies using [conda](https://www.anaconda.com/docs/getting-started/miniconda/main) with a new environment:  
`conda create --name gpid`

Activate conda environment:  
`conda activate gpid`

Install BLAST and R:  
`conda install blast=2.17.0 r=4.5.0`  

Install R packages:  
`conda install r-optparse=1.7.5 r-dplyr=1.1.4 r-tidyr=1.3.1 r-strex=2.0.1 r-withr=3.0.2 r-ggplot2=4.0.0 r-rcolorbrewer=1.1_3 r-ggtext=0.1.2`

## Run pipeline
Once you have downloaded the GitHub repository and installed the dependencies, you can run the GPID pipeline as follows:  
1. Activate conda environment:  
`conda activate gpid`  
2. Run GPID pipeline:  
`bash gpid.sh --input <file> [--performance <file>] [--thresholds <file>] [--confidence <file>] [--grouping <file>]`  
  
When you are done, deactivate the conda environment again using:  
`conda deactivate`

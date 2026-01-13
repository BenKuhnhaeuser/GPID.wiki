This page contains instructions to set up the software environment for running the GeneParliamentID (GPID) pipeline.

## GeneParliamentID scripts
### Download scripts
Options:
1. Clone the repository (recommended)  
`git clone https://github.com/BenKuhnhaeuser/GPID.git`  
This option also downloads all example files and calibration file templates. If using this option, the `scripts` folder will be placed in the main `GPID` directory downloaded.

2. Download the scripts using the command line  
`wget https://github.com/BenKuhnhaeuser/GPID/raw/refs/heads/main/scripts`   

3. Download the scripts manually by [clicking this link](https://github.com/BenKuhnhaeuser/GPID/raw/refs/heads/main/scripts).

Each of these options will download a folder `scripts` with the following scripts:
- `gpid`: The main script, to be used with the command line
- `parliament.R`: an R script that is called internally by `gpid`. This script cannot be used on its own.
- `calibration.R`: an interactive R script for method calibration
  
### Make scripts executable
First, navigate to the scripts folder.  
In the scripts folder, make the command line scripts executable using `chmod +x`:  

`chmod +x gpid parliament.R`

### Add `scripts` folder to your `PATH`
To be able to run the script from anywhere on your machine, you need to add the scripts directory to your `PATH`.  
There are two options for doing this:  
  
**1. Temporary PATH modification**  
`export PATH=$PATH:/path/to/gpid/scripts`  
- This adds the directory to the end of your PATH for the current shell session only  
- Once you close the terminal or start a new shell, this change disappears  
- You therefore need to run this command each time you open a new terminal
  
**2. Permanently add PATH to shell startup file**  
To do this, you need to include the same line in your shell startup file (`~/.bashrc`, `~/.zshrc`, etc.):  
`export PATH=$PATH:/path/to/gpid/scripts`    
- This startup file is located in your home directory `~/`.
- Note that this file is often hidden.
- Use a text editor such as `nano` or `vim` for editing the file.  
  
This change only takes effect when you open a new terminal. If you want it to take effect immediately, reload the startup file:  
`source ~/.bashrc` or `source ~/.zshrc`

### Verify that scripts can be executed
To verify that the scripts can now be executed, run from any location:  
`gpid`  

This results in the following message:  
```
Usage: gpid -i <sample directory> -r <reference directory> -g <gene performance file> -t <thresholds file> -c <confidence support file> [-s <species groups file>]
```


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
  - ggtext 0.1.2
  - svglite 2.2.2

### Installation of dependencies
We recommend installation of all dependencies using [conda](https://www.anaconda.com/docs/getting-started/miniconda/main) with a new environment:  
`conda create --name gpid`

Activate conda environment:  
`conda activate gpid`

Install BLAST and R:  
`conda install blast=2.17.0 r=4.5.0`  

Install R packages:  
`conda install r-optparse=1.7.5 r-dplyr=1.1.4 r-tidyr=1.3.1 r-strex=2.0.1 r-withr=3.0.2 r-ggplot2=4.0.0 r-ggtext=0.1.2 r-svglite=2.2.2`
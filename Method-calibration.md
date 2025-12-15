# Overview

This page walks you through the process of selecting the optimal parameters for the GeneParliamentID pipeline for any lineage, step by step.  
For method calibration, you require a test dataset (see below) and a reference dataset.

## Test dataset

Method calibration requires a test dataset of samples with known species identity. Test samples should be expert-identified, e.g. by taxonomists. Voucher specimens of the test samples should be deposited in a museum or herbarium to allow validation of the identification. Gene sequences of the test samples can be retrieved from targeted sequence capture data using, for example, [HybPiper](https://github.com/mossmatters/HybPiper) or [CAPTUS](https://github.com/edgardomortiz/Captus).   
  
**Guidelines for assembling a good test dataset:**
- Reflect the taxonomic diversity of species across the lineage of interest. This is to ensure that the method is calibrated for the entire lineage, including taxonomically challenging species. 
- Reflect different data qualities. This helps to identify minimum thresholds for data quality.
- Sufficient number of test samples. The more samples, the more reliable the method calibration will be. While we can't offer a definitive number, we found that approximately 100 samples can allow good insights into the effect of different calibration decisions.

## Method calibration
Method calibration involves running the GeneParliamentID pipeline with a large number of different settings to assess the effect of different pipeline parameters and filtering thresholds on overall accuracy (the percentage of correctl identified samples) and retrievability (the percentage of samples retrieved following application of filters). For each parameter that can be changed, a plot of accuracy and retrievability depending on the filtering threshold is produced. This enables you to make an informed decision on the optimal thresholds and parameters in four steps (see below), one at a time:  

1. Select optimal **alignment filtering thresholds**
2. Calculate gene performance (percentage of correct identifications) and select optimal **gene performance thresholds**
3. Select minimum **parliament size threshold**  
4. **Estimate confidence** of identification depending on the percentage of genes supporting the top identification  

After each calibration step, the optimal thresholds need to be **manually specified**. This optimal threshold is then fixed for the remaining calibration steps. For example, once optimal alignment filtering thresholds have been specified, these thresholds are then applied to all subsequence calibration steps.  

To allow full flexibility in selecting parameters, method calibration is conducted as an interactive R script `calibration.R`. 

# Requirements
## Test dataset
Directory containing multiple unaligned genes, each comprising all retrieved sequences for the test samples.  
    
**Requirements:**  
- Gene sequences need to be unaligned and in `.FNA` format.
- Gene names need to match the gene names in the reference dataset.  
- Each test sample name needs to start with genus and species name `<Genus>_<species>`, followed by a unique identifier for the sample.
- Use underscores `_` as separators in the sample names.
- Sample names in each file need to be identical.  

**Example contents of test sample directory**   
Gene1.FNA:
```
>Entandrophragma_angolense_Test_CQL_38
CTCCCATATAGGGGTGCTTGGTTGTGGGTGGGTTCTGAGATGATTCATTTAATGGAACTT
CCAAATCCAGATCCCTTAACTGGACGACCGGCACATGGTGGTCGAGATCGTCATACTTGT
ATTGCGATTCGAGATGTGTCTAAACTCAAAATAATCCTTGATAAAGCAGGTATTCCTTAC
>Entandrophragma_bussei_Test_CQL_EB63
CTCCCATATAGGGGTGCTTGGTTGTGGGTGGGTTCTGAGATGATTCATTTAATGGAACTT
CCAAATCCAGACCCCTTAACTGGACGACCGGCACATGGTGGTCGAGATCGTCATACTTGT
ATTGCGATTCGAGATGTGTCTAAACTCAAAATAATCCTTGATAAAGCAGGTATTCCTTAC
>Entandrophragma_candollei_Test_CQL_72
CTTCCGTATAGGGGTGCTTGGTTGTGGGTGGGTTCTGAGATGATTCATTTAATGGAACTT
CCAAATCCAGACCCCTTAACGGGACGACCGGCACATGGTGGTCGAGATCGTCATACTTGT
ATTGCGATTCGAGATGTGTCTAAACTGAAAATAATCCTTGACAAAGCAGGTGTTCCTTAC
```  

Gene2.FNA:  
```
>Entandrophragma_angolense_Test_CQL_38
GTTGGGGATCTACACGGAGACCTTGATCAAGCGAGATGTGCACTTGAGATTGCTGGTGTC
>Entandrophragma_bussei_Test_CQL_EB63
GTTGGGGATCTACACGGAGACCTTGATCAAGCGAGATGTGCACTTGAGATTGCTGGTGTC
>Entandrophragma_candollei_Test_CQL_72
GCTGGGGATCTACATGGAGACCTTGATCAAGCAAGATGTGCACTTGAGATTGCTGGTGTC
```  

Gene3.FNA:  
```
>Entandrophragma_angolense_Test_CQL_38
GAATCTCAAGGATTAACATCTCGACGATTGTGTCTTACATGTATATGTTCAACTCTAGCT
CTGATTAACAGTTCCGGCACGTTGGTTTCTGTACAAAAGGCAATTGCTTTGGAAGGAAAA
>Entandrophragma_bussei_Test_CQL_EB63
GATATGTGTGGTGGTACAGGAAAATGGAAAGCTCTCAACAGAAAACGTGCTAAAGATGTT
TACGAGTTTACAGAATGTCCAAATTGTTATGGTCGTGGGAAACTTGTGTGTCCGGTTTGC
>Entandrophragma_candollei_Test_CQL_72
GAATCTCAGATATCAACATCTCGCCGTTGGTGCCTTACGTGTATACTTACATGTATATGT
TCAACTCTAGCTCTGATTAACAGTTCCGGCACATTGGTTTCTGTACAAAAGGCAATTGCT
```  

## Reference dataset
Directory containing multiple unaligned genes, each comprising all retrieved sequences for the test samples.  
The structure and requirements are the same as for the test dataset.   
    
**Requirements:**  
- Gene sequences need to be unaligned and in `.FNA` format.
- Gene names need to match the gene names in the test dataset.  
- Each reference sample name needs to start with genus and species name `<Genus>_<species>`, followed by a unique identifier for the sample.
- Use underscores `_` as separators in the sample names.
- Sample names in each file need to be identical.  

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

# Preparation: Get best match per gene and sample
As a preparation for method calibration, we need to match all test samples against the reference dataset using BLAST, gene by gene.  

### Load environment and specify files
Enable conda environment  
`conda activate gpid`

Specify path to test sample directory (CHANGE TO YOUR PATH)  
`test_dir=<PATH/TO/TEST_DIR>`  

Specify path to reference directory (CHANGE TO YOUR PATH)  
`ref_dir=<PATH/TO/REF_DIR>`  

Provide list with all genes  
`genelist=genelist.txt`  
- The file `genelist.txt` needs to contain the names of all genes that were retrieved, one per line. 
  For example:  
  ```
  Gene1
  Gene2
  Gene3
  ```

### Run BLAST on all genes 
The following script matches the test samples against the reference samples for each gene in the gene list. It then retrieves the best match per gene and sample, and combines them in a single file `blast.tsv` that serves as input for method calibration.  
```
for gene in `cat $genelist`; do

        # Make BLAST database
        makeblastdb -in "$ref_dir"/"$gene".FNA -parse_seqids -dbtype nucl

        # Match query samples against BLAST database
        blastn -query "$test_dir"/"$gene".FNA -db "$ref_dir"/"$gene".FNA -task megablast -outfmt "6 qseqid sseqid pident length mismatch gapopen evalue bitscore" -max_target_seqs 1000000 |

        # Sort by query (k1,1) and then by bit score (k8,8), descending and numerical (rn), shuffing identical reference queries (k2,2R)
        sort -t $'\t' -k1,1 -k8,8rn -k2,2R |

        # Get first match per query (which is the one with the highest bit score)
        awk '!seen[$1]++' |

        # Add gene name as the first column
        awk -v genename="$gene" '{print genename "\t" $0}' ; done |

        # Add header row and combine individual searches in a single file
        sed '1i gene\tquery\ttarget\tpident\tlength\tmismatch\tgapopen\tevalue\tbitscore' > blast.tsv
```

# Method calibration
Method calibration is performed using the interactive script `calibration.R`, which contains detailed step-by-step instructions. For each calibration step, one or multiple figures and corresponding tables are produced to enable an informed decision on the parameters optimal for the given dataset.

The script requires the file `blast.tsv` as an input. Optionally, a file specifying for each species a species group can be provided.  

Places in the script where user input is required are highlighted using `INPUT REQUIRED`.

**Adjusting thresholds**
- Thresholds are always defined as a sequence (seq) of values between a minimum value and maximum value, with the specified step size
- E.g., "seq(50,100,1)" creates thresholds from 50 to 100 in steps of 1
- Thresholds can be adjusted for each variable as desired by changing the minimum, maximum, or step size

## 1. Alignment filtering thresholds
In step 1, the script explores the impacts of different filtering thresholds for the following alignment variables, assessing each variable independently:
- Minimum alignment similarity
- Minimum alignment length
- Maximum alignment gap openings
- Maximum alignment mismatches
- Maximum E-value
- Minimum Bit-score  

Based on the figures produced, the optimal thresholds for the dataset need to be specified for each variable.  
Guidelines:
- To decide on which alignment filtering thresholds are optimal, we recommend balancing accuracy with retrievability.
- Keep in mind that stricter filtering thresholds often lead to higher accuracy but lower retrievability.
- As a default, thresholds established in the main manuscript across rattans and mahoganies are specified.

**Example:**  
The below figure shows the impact of increasing minimum thresholds for alignment length on accuracy and retrievability.  
Accuracy (solid line) initially slightly increases at a threshold of 100 bp, but decreases again at higher thresholds.
Retrievability (dashed line) remains initially initially at maximum until 800 bp, and decreases at higher thresholds.  
Overall, a threshold of 100 bp is selected as optimal because it optimises accuracy whilst maintaining maximum retrievability.
![1_alignment_length](https://github.com/user-attachments/assets/d7815f38-8bea-44a4-80b9-21d1a020c7d6)

## 2. Gene performance
 









# PLEIO walkthrough 
This walkthrough aims to help you understand the whole analysis process using `pleio` and `pleiotropyPlot`.

 - Task 1: Learn how to identify noble pleiotropic loci of 18 cardiovascular disease related traits by conducting association analysis with `pleio` (python package)
 - Task 2: Learn how to generate a pleiotropy plot using `pleiotropyPLot` (R package). Here, we provide examplary code (example.R) that can generate pleiotropy plot of a SNP `rs12073392`.

## Requirements and dependencies
In this tutorial, you will use R package `pleiotropyPlot` to generate a circular plot that help you understand the genetic structure of a SNP between multiple different traits.
In order to run `pleiotropyPlot`, the following R dependencies must be installed in your system

- R >= 3.6.x 
- circlize >= 0.4.8
- ComplexHeatmap >= v.2.0.0

To install the `pleiotropyPLot` on your local machine, please run the following commands in R:
```
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install("ComplexHeatmap")

source("http://jtilly.io/install_github/install_github.R")
install_github("cuelee/pleiotropyPlot")
```

<br>

## Download example data set
Run the following command from the directory where `pleio` is installed:
```
wget http://software.buhmhan.com/PLEIO/example/CVD_18_CHR1.zip
wget http://software.buhmhan.com/PLEIO/example/example.R
unzip CVD_18_CHR1.zip -d example
cd example
```

<br>

## Run PLEIO

Run the following command from the directory where `pleio` is installed:

```
./pleio \ 
--metain example/input.txt.gz \
--sg example/sg.txt.gz \
--ce example/re.txt.gz \
--nis 100000 \
--parallel \
--create \
--out example/output
```

In the command above, users should specify the full path to the following files:
1. `input.txt.gz`: each line represents standardized (eta scale) summary statistics for a SNP. This file requires header whose first column indicates `RSID` and others indicate standardized effect sizes and corresponding standard errors. 
2. `sg.txt.gz`: the genetic covariance matrix.
3. `re.txt.gz`: the environmental correlation matrix.

This command will generate analysis results (where the path and the filename can be changed with the flag `--out`):
1. `output.isf`: this file contains tabulated probability density of the null distribution of given inputs. 
2. `output.log`: this file contains a log.
3. `output.txt.gz`: This file provides the association results of the `pleio` analysis.

## Run pleiotropyPlot 

`pleiotropyPlot` uses multiple inputs, each of which requires unique data type and structure. 
To make this preprocess easy for users, we provide the example.R code, which automatically processes the input files and generates an examplary result.

To run `example.R`, please follow the procedure:
1. Please collect input files of pleiotropyPlot in a directory (let us call this directory `input_directory`). The `input_directory` must contains the following:
	- `input.txt.gz` [can be found at `CVD_18_CHR1.gz`]
	- `sumstats.txt.gz` [can be found at `CVD_18_CHR1.gz`]
	- `heritability.txt.gz` [can be found at `CVD_18_CHR1.gz`]
	- `rg.txt.gz` [can be found at `CVD_18_CHR1.gz`]
	- `snp.txt.gz` [can be found at `CVD_18_CHR1.gz`]
	- `traits.txt.gz` [can be found at `CVD_18_CHR1.gz`]
	- `1000G_SNP_CHR_BP_A1_A2_CHR1.txt` [can be found at `CVD_18_CHR1.gz`]
	- `output.txt.gz` [output file from the `pleio` analysis] 
	 
2. Make sure that you installed pleiotropyPLot in your local machine and check the filenames specified in `example.R`. All filenames must match.
3. You can run `example.R` with the command:

```
./Rscript example.R [path to `input_directory`] 
```

This command will generate `rs12073392.jpeg` at the `input_directory`.
To generate a pleiotropy plot for SNPs other than rs12073392, you can add RSIDs in snp.txt.gz. 
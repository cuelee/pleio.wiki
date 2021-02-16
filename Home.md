### **Note that we are currently revising the PLEIO wiki page. Some pages and links may be not working properly during this revision.**

Welcome to the `PLEIO` wiki. This `Home` wiki page provides an overview of the various functions provided by `PLEIO`. PLEIO offers software packages consisting of several executable files. The wiki pages, one for each executable, provide detailed explanations and examples for each executable.

# Overview
If you are new to data analysis with PLEIO, you can proceed with the analysis by following the instructions provided below.

## Preparation for PLEIO analysis 

`PLEIO` requires the following three inputs to conduct joint-analysis of multiple traits.

1. The effect sizes estimates and standardized errors of each summary statistics in a standardized scale
2. Genetic covariance matrix between traits included in the analysis
3. Environmental correlation matrix between traits included in the analysis

### The input file format
Let assume that we combines three summary statistics named 'trait_A', 'trait_B', and 'trait_C'

1. meta-analysis input data
A single text file (can be gzipped) with header where the first column name is 'SNP' followed by effect size('[trait name]_beta') and standard error('[trait name]_se') of each trait.

(Example)

|SNP|trait_A_beta|trait_A_se|trait_B_beta|trait_B_se|trait_C_beta|trait_C_se|
|---|---|---|---|---|---|---|
|rs12|0.23|0.01|0.1|0.02|0.94|0.08|
|rs24|0.93|0.1|0.09|0.005|0.23|0.1|
|rs36|1.32|0.06|0.02|0.04|1.3|0.02| 
|:|:|:|:|:|:|:|
2. Genetic covariance matrix 
A single text file (can be gzipped) of N by N matrix (where N is the number of traits) with header (trait names)

|trait_A|trait_B|trait_C|
|---|---|---|
|1.3|0.23|0.04|
|0.23|2.3|0.01|
|0.04|0.01|1.1|

3. Environmental correlation matrix 
A single text file (can be gzipped) of N by N matrix (where N is the number of traits) with header (trait names)

|trait_A|trait_B|trait_C|
|---|---|---|
|1.01|0.3|0.04|
|0.3|0.99|0.45|
|0.04|0.45|1.0|

**This task involves converting the observed effect size and standard error to standardized scales described in the manuscript -[LINK](https://www.sciencedirect.com/science/article/abs/pii/S0002929720304353)-, which can make generating the above inputs difficult for non-experts. Instead, users can use the automation code "ldsc_preprocess" provided by PLEIO to generate the inputs of PLEIO listed above. Please check [HERE](https://github.com/cuelee/pleio/wiki/Generating-Input-files-from-summary-statistics-data) for more details. .**


### **Note that we are currently revising the PLEIO wiki page. Some pages and links may be not working properly during this revision.**

Welcome to the `PLEIO` wiki. This `Home` wiki page provides an overview of the various functions provided by `PLEIO`. PLEIO offers software packages consisting of several executable files. The wiki pages, one for each executable, provide detailed explanations and examples for each executable.

# Overview
If you are new to data analysis with PLEIO, you can proceed with the analysis by following the instructions provided below.

## Preparation for PLEIO analysis 

`PLEIO` requires the following three inputs to conduct joint-analysis of multiple traits.

1. the effect sizes estimates and standardized errors of each summary statistics in a standardized scale
2. Genetic correlation matrix between features included in the analysis
3. Non-genetic correlation matrix between features included in the analysis

### The input file format
Let assume that we combines three summary statistics named 'trait_A', 'trait_B', and 'trait_C'

1. summary statistics of multi-trait (meta-analysis input)
In this text file, the first column name is 'SNP', followed by the column names of effect size and standard error for each trait as follows: [trait name]_beta','[train name]_se'

|SNP|trait_A_beta|trait_A_se|trait_B_beta|trait_B_se|trait_C_beta|trait_C_se|
|---|---|---|---|---|---|---|
|rs12|0.23|0.01|0.23|0.01|0.23|0.01|
|rs12|0.23|0.01|0.23|0.01|0.23|0.01|
|rs12|0.23|0.01|0.23|0.01|0.23|0.01| 



This task involves converting the observed effect size and standard error to different scales, and because of this, generating the above input can be difficult for non-experts. To support this task, we provide an automation code "ldsc_preprocess" that automatically generates inputs to PLEIO.


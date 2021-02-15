### **Note that we are currently revising the PLEIO wiki page. Some pages and links may be not working properly during this revision.**

Welcome to the `PLEIO` wiki. This `Home` wiki page provides an overview of the various functions provided by `PLEIO`. PLEIO offers software packages consisting of several executable files. The wiki pages, one for each executable, provide detailed explanations and examples for each executable.

# Overview
## Preparation for PLEIO analysis 
**If you have collected several GWAS summary statistics for PLEIO analysis, use ldsc_preprocess to generate standard input for PLEIO analysis, as instructed on the following [wiki page](https://github.com/cuelee/pleio/wiki/Generating-Input-files-from-summary-statistics-data).** 

`PLEIO` requires the following three inputs to conduct joint-analysis of multiple traits.

1. the effect sizes estimates and standardized errors of each summary statistics in a standardized scale
2. Genetic correlation matrix between features included in the analysis
3. Non-genetic correlation matrix between features included in the analysis

where the formats of these input files can be found elsewhere [LINK]()

This task involves converting the observed effect size and standard error to different scales, and because of this, generating the above input can be difficult for non-experts. To support this task, we provide an automation code "ldsc_preprocess" that automatically generates inputs to PLEIO.


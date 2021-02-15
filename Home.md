### **Note that we are currently revising the PLEIO wiki page. Some pages and links may be not working properly during this revision.**

Welcome to the `PLEIO` wiki. This `Home` wiki page provides an overview of the various functions provided by `PLEIO`. PLEIO offers software packages consisting of several executable files. The wiki pages, one for each executable, provide detailed explanations and examples for each executable.

# Overview
**If you want to conduct a PLEIO analysis and have collected multiple GWAS summary statistics for various traits, you can proceed with your analysis in the order of the instructions provided below.** 

## Preparation for PLEIO analysis 

`PLEIO` requires the following three inputs to conduct joint-analysis of multiple traits.

1. the effect sizes estimates and standardized errors of each summary statistics in a standardized scale
2. Genetic correlation matrix between features included in the analysis
3. Non-genetic correlation matrix between features included in the analysis

where the formats of these input files can be found elsewhere [LINK]()

This task involves converting the observed effect size and standard error to different scales, and because of this, generating the above input can be difficult for non-experts. To support this task, we provide an automation code "ldsc_preprocess" that automatically generates inputs to PLEIO.


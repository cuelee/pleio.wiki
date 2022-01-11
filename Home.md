# Overview
If you are new to PLEIO, you can proceed with the analysis by following the instructions provided below.

# Executable files included in the PLEIO package
1. pleio.py
`pleio.py` is a python code that can analyze multiple GWAS summary statistics to test per-SNP associations. This python executable requires three inputs: 
- summary statistics on a standardized scale (If you are unsure whether your summary statistics are standardized, please refer to [Here](https://github.com/cuelee/pleio/wiki/Standardization-of-raw-summary-statistics) for standardization of effect sizes.)
- Genetic covariance matrix between traits
- Environmental(Non-genetic) correlation matrix between traits

2. ldsc_preprocess.py
`ldsc_preprocess.py` is a python code that can convert a set of raw GWAS summary statistics into `pleio.py`'s inputs. `ldsc_preprocess.py` uses other 3rd party software [`ldsc`](https://github.com/bulik/ldsc) to estimate genetic covariance and environmental correlation matrices. This python executable requires three inputs: 
- A text file containing traits' information 
  - path to summary statistics
  - trait sample & population prevalence
  - the type of each trait (binary or quantitative)
- LD score for LDSC analysis

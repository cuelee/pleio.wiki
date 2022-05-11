# What is ldsc_preprocess?
`ldsc_preprocess`, located in the standard installation path of` PLEIO`, offers an automated process for generating PLEIO inputs with [LDSC software] (https://github.com/bulik/ldsc). This code uses multi-summary statistics data (formatted as standard LDSC input) as input, estimates both genetic covariance and environmental correlation matrices across traits, and generates the standardized summary statistical data entered by PLEIO.

# pre-requirements to use ldsc_preprocess
For the use of `ldsc_preprocess`, you have to install `LDSC` in the directory where `PLEIO` is installed. Use the following command at where the `PLEIO` is installed: 
```
git clone https://github.com/bulik/ldsc.git
```

In order to install the Python dependencies, you will need the Anaconda Python distribution and package manager. After installing Anaconda, run the following commands to create an environment with `LDSC`'s dependencies:
```
conda env create --file ldsc/environment.yml
source activate ldsc
```
Once the above has completed, you can run:
```
./ldsc/ldsc.py -h
./ldsc/munge_sumstats.py -h
./ldsc_preprocess.py -h
```
# ldsc_preprocess requires the following input
1. --input [file]: This file is a tab-delimited file that is required to run ldsc_preprocess. The first line is the header with the following columns: FILE, TYPE, SPREV, PPREV, NAME

For each trait, please provide the following information.
- FILE: The path to the input GWAS summary statistic data.
  - Each GWAS summary statistics files used in `ldsc_preprocess` must have the following headers:
    - SNP: variant name
    - N: sample number
    - A1: risk allele
    - A2: reference allele
    - P: p-value
    - Z: z-score
- TYPE: A string value (quantitative or binary) that describes type of the trait.
- SPREV: The sample prevalence value (for quantitative characteristics, use nan).
- PPREV: The disease prevalence value (for quantitative characteristics use nan).
- NAME: User specified name to be used in the output provided by ldsc_preprocess.
2. --ref-ld_chr [folder]: Specify the path of LD-score data required for LDSC analysis. (For more information, please check LDSC github.)
3. --w-ld_chr [folder]: Specify the path of LD-score data required for LDSC analysis. (For more information, please check LDSC github.)

# Use of ldsc_preprocess using example files 
The following tutorial explains how to generate `PLEIO` input using example data set. This tutorial requires downloading of approximately 50 MB of data.

In the directory where you installed `PLEIO`, please enter the following command to create a `PLEIO` input file of summary statistics of Major coronary heart disease event and triglycerides obtained from UKBB samples.
```
wget https://www.dropbox.com/s/ot5s64pia2pzfle/I9_CHD.ldsc.imputed_v3.both_sexes.tsv.bgz
wget https://www.dropbox.com/s/trurm9n3nkaki2z/30870_irnt.imputed_v3.ldsc.both_sexes.tsv.gz
wget https://data.broadinstitute.org/alkesgroup/LDSCORE/eur_w_ld_chr.tar.bz2
wget https://data.broadinstitute.org/alkesgroup/LDSCORE/w_hm3.snplist.bz2
wget https://zenodo.org/record/4467094/files/input_list.txt
gunzip -c I9_CHD.ldsc.imputed_v3.both_sexes.tsv.bgz > I9_CHD.ldsc.imputed_v3.both_sexes.tsv
gunzip -c 30870_irnt.imputed_v3.ldsc.both_sexes.tsv.gz > 30870_irnt.imputed_v3.ldsc.both_sexes.tsv
tar -jxvf eur_w_ld_chr.tar.bz2
bunzip2 w_hm3.snplist.bz2

./ldsc_preprocess.py \
 --input input_list.txt \
 --ref-ld-chr eur_w_ld_chr/ \
 --w-ld-chr eur_w_ld_chr/ \
 --out output

cd output
```

This code produces the following five result files.
```
1. metain.txt.gz : This file contains the standardized effect sizes and corresponding standard errors of input summary statistics
2. sg.txt.gz : Genetic covariance matrix
3. ce.txt.gz : Environmental correlation matrix 
4. snps.txt.gz : The list of included genetic variants(SNPs) 
5. log.txt : Log file
```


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





"ldsc_preprocess" standardizes the observed effect size according to the method proposed in the PLEIO [manuscript](https://www.sciencedirect.com/science/article/abs/pii/S0002929720304353), and calculates the correlation matrix using LDSC. For more information on how to use "ldsc_preprocess" check [here](https://github.com/cuelee/pleio/wiki/Creating-PLEIO-input-files-from-GWAS-summary-statistics-data). 
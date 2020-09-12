The following three inputs are required to proceed with `PLEIO` analysis.

1. summary statistics
2. genetic covariance matrix
3. error correlation matrix

`PLEIO` offers `ldsc_preprocess`, a python code that automatically generate the three inputs files required for the PLEIO analysis. For more information, please check [Here](https://github.com/hanlab-SNU/pleio/wiki/generating-Input-files-from-summary-statistics-data).


## Summary statistics
The file contains the standardized effect size and standard error values of traits of interest that can be obtained from any databases. Each value is tab-separated, and the first column should contain SNP ID (e.g. rsID). This file must have a header line. The first value of the header is 'SNP', and from the second, it is in the format of 'traitA_beta', 'traitA_se', 'traitB_beta', 'traitB_se', ...

Let we assume we collected three traits ['traitA','traitB','traitC']

The first few lines of the PLEIO input file should look like this
```
SNP         traitA_beta   traitA_se   traitB_beta   traitB_se   traitC_beta   traitC_se
rs3003902   0.000998255   0.0045451   -0.00368294   0.0094183   -0.00015244   0.0108841
rs12128431  0.000632379   0.0045451   0.001246537   0.0094184    0.00562966   0.0108842
rs1890775   -0.00181131   0.0045451   -0.00546776   0.0094184    -0.0003920   0.0108841
...
```

## Genetic covariance matrix
The file contains the genetic covariance between the traits of interest. Each value is tab-separated, and the first row is the header. The header contains the name of traits matching to the names in the PLEIO input data above. 

The first few lines of the genetic covariance matrix data should look like this
```
traitA   traitB   traitC
0.1231   0.0045   -0.001
0.0045   0.4545   0.1245
-0.001   0.1245   0.5467
```

## Environmental correlation matrix
The file contains the error correlation, which can be due to the sample overlap between samples in summary statistic data included in the analysis. Each value is tab-separated, and the first row is the header. The header contains the name of traits matching to the names in the meta-analysis input data above. 

The first few lines of the genetic covariance matrix data should look like this
```
traitA   traitB   traitC
1.0000   -0.004   0.0213
-0.004   1.0000   -0.003
0.0213   -0.003   1.0000
```
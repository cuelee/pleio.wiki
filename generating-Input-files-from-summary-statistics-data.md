The following three inputs are required to proceed with PLEIO analysis.

1. meta-analysis input data
2. genetic covariance matrix
3. error correlation matrix

## Meta-analysis input data
The file contains the effect size and standard error values of traits of interest that can be obtained from any databases. Each value is tab-separated, and the first column should contain SNP ID (e.g. rsID). This file must have a header line. The first value of the header is 'SNP', and from the second, it is in the format of 'traitA_beta', 'traitA_se', 'traitB_beta', 'traitB_se', ...

The first few lines of the input.txt.gz file should look like this
```
SNP         traitA_beta   traitA_se   traitB_beta   traitB_se   traitC_beta   traitC_se
rs3003902   0.000998255   0.0045451   -0.00368294   0.0094183   -0.00015244   0.0108841
rs12128431  0.000632379   0.0045451   0.001246537   0.0094184    0.00562966   0.0108842
rs1890775   -0.00181131   0.0045451   -0.00546776   0.0094184    -0.0003920   0.0108841
.
.
.
```
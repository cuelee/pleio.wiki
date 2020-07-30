`PLEIO` package contains `ldsc_preprocess` which provides automated process for estimating both genetic covariance and environmental correlation matrices across multiple traits using [LDSC](https://github.com/bulik/ldsc) software and generating the standardized summary statistics data for `PLEIO` analysis. This code can be found in the default installation path of `PLEIO`.

For the use of `ldsc_preprocess`, you have to install `LDSC` in the directory where `PLEIO` is installed. Use the following command at where the `PLEIO` is installed: 
```
git clone https://github.com/bulik/ldsc.git
```

In order to install the Python dependencies, you will need the Anaconda Python distribution and package manager. After installing Anaconda, run the following commands to create an environment with LDSC's dependencies:
```
conda env create --file environment.yml
source activate ldsc
```
Once the above has completed, you can run:
```
./ldsc/ldsc.py -h
./ldsc/munge_sumstats.py -h
./ldsc_preprocess
```

The tutorial provided below explains how to create PLEIO inputs using the two summary statistics provided by [LDSC GitHub Wiki](https://github.com/bulik/ldsc/wiki/Heritability-and-Genetic-Correlation).



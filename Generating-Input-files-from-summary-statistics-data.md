`PLEIO` provides `ldsc_preprocess` code to automatically estimate genetic covariance and environmental correlation matrices and generate standardized summary statistics data using [LDSC](https://github.com/bulik/ldsc) software. The code (`ldsc_preprocess`) can be found in the default installation path of `PLEIO`.

For the use of `ldsc_preprocess`, you have to install `LDSC` in the path where `PLEIO` is installed.
```
git clone https://github.com/bulik/ldsc.git
```

In order to install the Python dependencies, you will need the Anaconda Python distribution and package manager. After installing Anaconda, run the following commands to create an environment with LDSC's dependencies:
```
conda env create --file environment.yml
source activate ldsc
```
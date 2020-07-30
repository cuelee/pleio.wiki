`ldsc_preprocess`, which can be found in the default installation path of `PLEIO`, provides automated process for generating PLEIO input using [LDSC](https://github.com/bulik/ldsc) software. This code takes multiple summary statistics (which has LDSC sumstats.gz format) as input, estimates both genetic covariance and environmental correlation matrices across traits, and generates the PLEIO's input standardized summary statistics data.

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

The tutorial below explains how to create PLEIO inputs using the two summary statistics provided by [LDSC GitHub Wiki](https://github.com/bulik/ldsc/wiki/Heritability-and-Genetic-Correlation) page. 

This tutorial requires downloading about 50 MB of data.

If you want to generate PLEIO input files using UKBB summary statistics of Major coronary heart disease event and Triglyceride, type these commands from where you installed PLEIO:
```
wget https://www.dropbox.com/s/ot5s64pia2pzfle/I9_CHD.ldsc.imputed_v3.both_sexes.tsv.bgz
wget https://www.dropbox.com/s/trurm9n3nkaki2z/30870_irnt.imputed_v3.ldsc.both_sexes.tsv.gz
wget https://data.broadinstitute.org/alkesgroup/LDSCORE/eur_w_ld_chr.tar.bz2
wget https://data.broadinstitute.org/alkesgroup/LDSCORE/w_hm3.snplist.bz2
wget http://software.buhmhan.com/PLEIO/LDSC_preprocess/input_list.txt

gunzip -c I9_CHD.ldsc.imputed_v3.both_sexes.tsv.bgz > I9_CHD.ldsc.imputed_v3.both_sexes.tsv
gunzip -c 30870_irnt.imputed_v3.ldsc.both_sexes.tsv.gz > 30870_irnt.imputed_v3.ldsc.both_sexes.tsv
tar -jxvf eur_w_ld_chr.tar.bz2
bunzip2 w_hm3.snplist.bz2

./ldsc_preprocess \
 --input ldsc_preprocess_input.txt \
 --ref-ld-chr eur_w_ld_chr/ \
 --w-ld-chr eur_w_ld_chr/
 --out output
```







If you do not have data available for `pleio`, you can download the following data and run an analysis.

[UKB_18_traits](https://www.dropbox.com/s/jn0syfoes5qv96v/UKB_tratis_CHR1.zip)

The data provided in the above example can be meta-analyzed using the following commands in the path where `pleio` is installed.

```
# Download Data
wget https://www.dropbox.com/s/jn0syfoes5qv96v/UKB_tratis_CHR1.zip
unzip UKB_tratis_CHR1.zip -d example

# run pleio
python pleio.py --metain example/input.txt.gz --sg example/sg.txt.gz --ce example/re.txt.gz --out output --create --nis 100000
or
python pleio.py --metain example/input.txt.gz --sg example/sg.txt.gz --ce example/re.txt.gz --out output --create --nis 100000 --parallel 
```
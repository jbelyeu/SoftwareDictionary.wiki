**Description**: Kmer-based database search engine for classifying metagenomic samples. Can be used with a number of different built-in databases (either default or user-supplied). 

**Installation**: Available from [centrifuge repo](https://github.com/infphilo/centrifuge), with more info available at the [centrifuge website](http://www.ccb.jhu.edu/software/centrifuge/).
```
git clone https://github.com/infphilo/centrifuge
cd centrifuge
make
sudo make install prefix=/usr/local
```

Running: Example from PoreCampUSA 2017, utilizing two different databases:
```
centrifuge -x /vol_c/public_data/centrifuge_dbs/p_compressed -U barcode01_fixed.fastq -S barcode01_pcomp.centrifuge --report-file barcode01_pcomp.centrifuge.report --mm
centrifuge -x /vol_c/public_data/centrifuge_dbs/nt -U barcode01_fixed.fastq -S barcode01.centrifuge --report-file barcode01.centrifuge.report --mm
```
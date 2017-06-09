**Description**: Search engine for metagenomic classification, similar to [Centrifuge](https://ccb.jhu.edu/software/centrifuge/). Kraken runs more quickly than centrifuge, but has less range/quality of classification.

**Installation**: Available from [kraken website](https://ccb.jhu.edu/software/kraken/) or [kraken repo](https://github.com/DerrickWood/kraken).

**Running**: Example from PoreCamopUSA 2017. Kraken uses a three-part process:
```
kraken --db /vol_c/public_data/kraken_dbs/minikraken_20141208/ --threads 10 --fastq-input --output barcode01.kraken barcode01_fixed.fastq
kraken-report --db /vol_c/public_data/kraken_dbs/minikraken_20141208/ barcode01.kraken > barcode01.kraken.report
kraken-mpa-report --db /vol_c/public_data/kraken_dbs/minikraken_20141208/ barcode01.kraken > barcode01.kraken.mpa.report
```
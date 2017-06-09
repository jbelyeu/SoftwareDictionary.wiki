Description: Correction module for contigs assembled with fast assembly methods like [miniasm](https://github.com/lh3/miniasm). Uses the raw contig FASTA, the original raw reads in FASTQ format and an overlap file in PAF or MHAP format containing overlaps between the reads and the contigs. Can also work with alignment rather than overlaps as explained in the repo.

Installation: Available from [racon](https://github.com/isovic/racon) repo. 
```
git clone https://github.com/isovic/racon.git  && cd racon && make modules && make tools && make -j
```
Running: Example from PoreCampUSA 2017:
```
minimap -t8 reads.fa AllJesterKing.fastq > reminimap.paf
 
/usr/local/racon/bin/racon AllJesterKing.fastq reminimap.paf reads.fa consensus.fa > racon.out
```
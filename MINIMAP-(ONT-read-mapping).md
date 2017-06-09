**Description**: mapper for long sequence sets to each other, like from one set of ONT reads to another (or itself), reads to a reference, or reads to contigs from an assembler such as [miniasm](https://github.com/lh3/miniasm).

Installation: Code available at the [minimap](https://github.com/lh3/minimap) repo;
```
git clone https://github.com/lh3/minimap && (cd minimap && make)
```

Running: The following is an example from PoreCampUSA 2017. We map the reads against each other with minimap, assembly contigs, convert the assembled reads from gfa to fa with awk, and remap the reads to the assembly.
```
minimap -Sw5 -L100 -m0 -t8 AllJesterKing.fastq AllJesterKing.fastq | gzip -1 > reads.paf.gz

miniasm -f AllJesterKing.fastq reads.paf.gz > reads.gfa

awk '/^S/{print ">"$2"\n"$3}' reads.gfa | fold > reads.fa

minimap -t8 reads.fa AllJesterKing.fastq > reminimap.paf
```
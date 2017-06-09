**Description**: Really fast de novo assembler for long, noisy reads (meaning ONT). No error correction, so [Canu](https://github.com/marbl/canu) is better if you want quality assembly, but miniasm is helpful for testing the possibility of assembly.

**Installation**: Available from [miniasm](https://github.com/lh3/miniasm) repo. 
`git clone https://github.com/lh3/miniasm && (cd miniasm && make)`

**Running**: The following is an example from PoreCampUSA 2017. We map the reads against each other with minimap, assembly contigs, convert the assembled reads from gfa to fa with awk, and remap the reads to the assembly.
```
minimap -Sw5 -L100 -m0 -t8 AllJesterKing.fastq AllJesterKing.fastq | gzip -1 > reads.paf.gz

miniasm -f AllJesterKing.fastq reads.paf.gz > reads.gfa

awk '/^S/{print ">"$2"\n"$3}' reads.gfa | fold > reads.fa

minimap -t8 reads.fa AllJesterKing.fastq > reminimap.paf
```
->Notice that you need [minimap](https://github.com/lh3/minimap) to use miniasm.
**Description**: A long, noisy read de novo assembler that excels with ONT or PacBio data. 

**Installation**: Available from the [canu](https://github.com/marbl/canu) repo or from the [release](https://github.com/marbl/canu/releases) page. _The example below is specific to canu version 1.5._
```
gunzip -dc canu-v1.5.tar.gz | tar -xf -

cd canu-1.5/src

make -j 8

cd ..
```

**Running**: 
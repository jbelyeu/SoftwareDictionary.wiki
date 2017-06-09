**Description**: A sorting tool to organize genomic files by a reference genome, maintaining the header as needed.

**Installation**: Available from the [gsort repo](https://github.com/brentp/gsort), the [gsort releases site](https://github.com/brentp/gsort/releases), or from [conda](https://conda.io/docs/intro.html) _(recommended)_.

**Running**: Example from gsort repo:
```
gsort --memory 1500 my.vcf.gz crazy.genome | bgzip -c > my.crazy-order.vcf.gz
```
## Installation

PlasmidID needs all scripts located in /bin folder to be in the PATH. In order to do so, you need to add the following command to .bashrc file, normally located in **/home/$USER/.bashrc**:

```bash
export PATH=$PATH:/PATH/TO/PPLASMIDID/plasmidID/bin
```

In order to execute it, user needs to install all dependencies and execute **plasmidID.sh** with the [required parameters](https://github.com/BU-ISCIII/plasmidID/wiki/Execution).

In order to download plasmidID just **clone the repository**.

## Hardware and software dependencies

### Software dependencies
You will need the following software:
* [Trimmomatic v0.33](http://www.usadellab.org/cms/?page=trimmomatic)(Optional)
* [Spades v3.8](http://cab.spbu.ru/software/spades/) (Optional)
* [Perl v5.26.0](https://www.perl.org/get.html)
* [NCBI_blast + v2.2.3](https://blast.ncbi.nlm.nih.gov/Blast.cgi?PAGE_TYPE=BlastDocs&DOC_TYPE=Download)
* [Bedtools v2.25](http://bedtools.readthedocs.io/en/latest/)
* [Bowtie 2 v2.2.4](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml)
* [SAMtools v1.2](http://samtools.sourceforge.net/)
* [prokka v1.12](http://www.vicbioinformatics.com/software.prokka.shtml)
* [cd-hit v4.6.6](http://weizhongli-lab.org/cd-hit/)
* [circos v0.69.3](http://circos.ca/software/download/circos/)

All these dependencies must be included in your $PATH for the pipeline to work without editing the code.

### Hardware and configuration
This pipeline has been run and tested with Centos 6.7 
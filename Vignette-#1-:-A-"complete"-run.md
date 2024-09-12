# Vignette #1: A full run

A "full" run of ShortStack uses all of the possible steps (see figure below).

[[https://github.com/MikeAxtell/ShortStack/blob/master/img/ShortStack_icons.png|alt=shortstack_workflow]]

## Inputs
- genome sequence in FASTA format, not yet indexed for bowtie nor for samtools
- one or more untrimmed FASTQ files of small RNA-seq data.
    - sRNA-seq FASTQ must be single-end, stranded, forward read, such that the first nucleotide of each read is the first nucleotide of the biological small RNA. Most reads are expected to be longer than the small RNA such that the sequencing adapters need to be trimmed from the 3' ends of the reads.
- A set of known mature microRNA sequences that the user wishes to search for (FASTA format, one sequence line per miRNA).

## Example data
This can be obtained from many places, including my server here:
### Arabidopsis thaliana genome
```
curl https://plantsmallrnagenes.science.psu.edu/ath-b10/Arabidopsis_thalianaTAIR10.fa -ko Arabidopsis_thalianaTAIR10.fa
```
### Example small RNA-seq data from Arabidopsis
First install NCBI's sra-tools. Assuming that `conda` is installed and the Bioconda channel is properly set up (see [here](https://bioconda.github.io/)), you can create a new environment for sra-tools like so:
```
conda create sra-tools sra-tools
```
Then, the three files can be retrieved from SRA like so:
```
conda activate sra-tools
prefetch SRR3222443 SRR3222444 SRR3222445
fasterq-dump SRR3222443 SRR3222444 SRR3222445
```
Be sure to switch back to your conda ShortStack environment. For instance, if you named your ShortStack environment "ShortStack4" as suggested in the [installation instructions](https://github.com/MikeAxtell/ShortStack), then:
```
conda activate ShortStack4
```
### known microRNAs
To get a list of known miRNAs, we will use all [miRBase](https://www.mirbase.org/) annotated mature miRNAs from miRBase. First, download the mature.fa file from miRBase at <https://mirbase.org/download/>. Then filter it to get only the ath ones (e.g. the ones from A. thaliana).
```
grep -A 1 '>ath' mature.fa | grep -v '\-\-' > ath_known_miRNAs.fasta
```
 




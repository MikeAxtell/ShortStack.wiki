# microRNA annotations
If ShortStack is asked to annotate *MIRNA* loci (`--known_miRNAs` and/or `--dn_mirna`) and one or more loci pass all the criteria, then there will be a directory called "strucVis" in the main output directory. Inside are PDF image files for each locus that passed all *MIRNA* criteria. The PDF images show the predicted secondary structure of a hypothetical precursor RNA. *It is important to note that the start and stop of this precursor are NOT EXPERIMENTALLY DETERMINED.* Instead, the precursor RNA is simply extended ~20 nucleotides on either end of the microRNA / miRNA* duplex. 

[[https://github.com/MikeAxtell/ShortStack/blob/master/img/Example_strucVis.png|alt=example_strucVis]]

The secondary structure is annotated with colors the correspond to small RNA-seq alignment depth coverage (raw reads, NOT reads per million) at each nucleotide position. This helps to visually show the microRNA/microRNA* pattern of read accumulation.

## Custom *MIRNA* visualization with strucVis
[strucVis](https://github.com/MikeAxtell/strucVis) is a standalone tool that is called by ShortStack to create the colorful *MIRNA* visualizations. Users can easily make their own `strucVis` calls of any genomic region so long as they already have a bam-formmated alignment file of their small RNA-seq reads. The `strucVis` executable will be in the user's environment along with a proper installation of ShortStack using conda / Bioconda. Here's an example of a custom `strucVis` call:
```
strucVis -b ExampleShortStackRun/merged_alignments.bam -g Arabidopsis_thalianaTAIR10.fa -c 5:7740583-7740720 -s minus -p custom_strucVis_file -n exampleLocus
```
A text-based representation of the locus goes to STDOUT, and the PDF image is in the working directory (here: "custom_strucVis_file.pdf"). See the [strucVis](https://github.com/MikeAxtell/strucVis) README for details.

# Genome browsers
ShortStack's output includes files that are directly useful for loading onto genome browsers. Additionally, a helper tool called [ShortTracks](https://github.com/MikeAxtell/ShortTracks) is installed with ShortStack. `ShortTracks` converts BAM files of aligned small RNA-seq date into bigwig formatted browser tracks. Importantly, ShortTracks can create bigwigs that address the unique visualization needs of small RNA seq data: Coverage by small RNA length and by genomic strand.

## Jbrowse2 - Desktop version (preferred)
[JBrowse2](https://jbrowse.org/jb2/) desktop version is my preferred genome browser for small RNA-seq data. This is because it has the capability of displaying "multi-wiggle" quantitative tracks. This allows visualization of small RNA-seq coverage, read-length, AND genomic strand on the same browser track. All three of these parameters are important for assessing small RNA data.

First create bigwig formatted tracks of small RNA coverage by size and strand. There are two ways to do this:

1. During the ShortStack run itself, use the option `--make_bigwigs`. This tells `ShortStack` to use `ShortTracks` to create the desired bigwig files after alignments. The `--make_bigwigs` option has no effect unless `ShortStack` is actually aligning reads.
2. Use `ShortTracks` to make the bigwig tracks manually, using an existing BAM file. `ShortTracks` will be installed in the same environment along with `ShortStack`. Here's how to make bigwig files by read length and strand.



## IGV

 
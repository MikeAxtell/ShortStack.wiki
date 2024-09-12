# microRNA annotations
If ShortStack is asked to annotate *MIRNA* loci (`--known_miRNAs` and/or `--dn_mirna`) and one or more loci pass all the criteria, then there will be a directory called "strucVis" in the main output directory. Inside are PDF image files for each locus that passed all *MIRNA* criteria. The PDF images show the predicted secondary structure of a hypothetical precursor RNA. *It is important to note that the start and stop of this precursor are NOT EXPERIMENTALLY DETERMINED.* Instead, the precursor RNA is simply extended ~20 nucleotides on either end of the microRNA / miRNA* duplex. 



The secondary structure is annotated with colors the correspond to small RNA-seq alignment depth coverage (raw reads, NOT reads per million) at each nucleotide position. This helps to visually show the microRNA/microRNA* pattern of read accumulation.


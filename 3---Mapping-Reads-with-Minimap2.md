# Mapping reads with Minimap2

Detail on Minimap2 can be found [here](https://github.com/lh3/minimap2). From their site, Minimap2 is a versatile sequence alignment program that aligns DNA or mRNA sequences against a large reference database. Typical use cases include: (1) mapping PacBio or Oxford Nanopore genomic reads to the human genome; (2) finding overlaps between long reads with error rate up to ~15%; (3) splice-aware alignment of PacBio Iso-Seq or Nanopore cDNA or Direct RNA reads against a reference genome; (4) aligning Illumina single- or paired-end reads; (5) assembly-to-assembly alignment; (6) full-genome alignment between two closely related species with divergence below ~15%.

Let's get started by making a directory for our Minimap2 analysis.

```
mkdir 3_minimap
cd 3_minimap
```

Then, I'm going to soft link my files over. 

```
ln -s ../1_reads/*.fastq .
ln -s ../1_reads/ref_genome/*.fasta .
```

Once we do that, we're ready to run Minimap2. For the PacBio reads, I ran the following code.

```
/sphinx_local/software/minimap2-2.24_x64-linux/minimap2 \
        -ax map-hifi \
        --eqx \
        -o pacbio.sam \
        -t 10 \
        Maustralasica_genome.4.fasta \
        microcitrus_australasica_pacbio.4.fastq 
```

This code has the following arguments:
> * `-ax` where I specified the type of sample we're working with
> * `-eqx` which outputs =/X CIGAR operators for sequence match/mismatch
> * `-o` which is the name of our output .SAM file
> * `-t` which is the number of threads I specified; please change depending on availability and load
> * input reference genome, which ends in .fasta in this case, but could also be .fa
> * and finally our input sequence that we are interested in analyzing

Similarly, we will run this again for the nanopore reads. You may want to do this in a second directory to avoid the Minimap2 overwriting itself. Note here that we change the `-ax` parameter to match our Nanopore reads.

```
/sphinx_local/software/minimap2-2.24_x64-linux/minimap2 \
        -ax map-ont \
        --eqx \
        -o nanopore.sam \
        -t 10 \
        Maustralasica_genome.4.fasta \
        microcitrus_australasica_nanopore.4.fastq 
```

Once this is complete, I have two .sam files - one named nanopore.sam for my Nanopore seqs, and then one named pacbio.sam for my PacBio HiFi seqs.



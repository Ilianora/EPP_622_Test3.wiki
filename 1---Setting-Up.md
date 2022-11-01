# Test 3

For this exam, I am going to identify structural variants from Microcitrus australasica chromosome 4. To begin, we're going to set up some directory organization. This will all be occurring within `/pickett_shared/teaching/EPP622_Fall2022/analysis_test3/`. The first thing to do is make a directory for our analysis.

```
mkdir <yourusername>
cd <yourusername>
```

Within this, I am going to set up a directory for my samples. We have both PacBio and Nanopore reads to work with that are already on the server, so we will soft-link these over into our `1_reads` directory that we are about to make within our username's directory.

```
mkdir 1_reads
cd 1_reads
ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/citrus_test2/microcitrus_australasica_pacbio.4.fastq .
ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/citrus_test2/microcitrus_australasica_nanopore.4.fastq .
```

We can check that these worked using `ls`, your samples should appear. Now that we've done that, we're going to add the reference genome. Keep in mind this is not typically provided, so you would have to find a reference genome that works for your samples. Regardless, we're going to soft link those reference files. I'm going to put them into their own directory for organization.

```
mkdir ref_genome
cd ref_genome
ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/citrus_test2/Maustralasica_genome.4.fasta .
```
# Using Sniffles

Sniffles documentation can be found [here](https://github.com/fritzsedlazeck/Sniffles). Sniffles accurately detects SVs on germlie, somatic, and population-level for PacBio and Oxford Nanopore read data.

We are first going to make another directory to run this in within our username's test directory.

```
mkdir 4_structural_variants
cd 4_structural_variants
```

We need to soft link our SAM files here.

```
ln -s ../3_minimap2/*.sam
```

We are going to turn our SAM file from Minimap2 into a BAM file. Once we do that, we will sort and index the output files. We'll use spack to open `samtools`. Then, we can use our sorted BAM files to get our VCF files.

```
spack load /r67sol
samtools view -b -@ 2 pacbio.sam > pacbio_sv.bam
samtools sort -@ 2 pacbio_sv.bam -o pacbio_sv.sorted.bam
samtools index pacbio_sv.sorted.bam

samtools view -b -@ 2 nanopore.sam > nanopore_sv.bam
samtools sort -@ 2 nanopore_sv.bam -o nanopore_sv.sorted.bam
samtools index nanopore_sv.sorted.bam

conda create -n sniffles
conda activate sniffles
conda install sniffles=2.0

sniffles --input pacbio_sv.sorted.bam --vcf pacbio_sv.vcf -t 8
sniffles --input nanopore_sv.sorted.bam --vcf nanopore_sv.vcf -t 8
conda deactivate
```

Once this is done, we can then produce the VCF stats.

```
conda create -n tabix -c bioconda tabix 
conda activate tabix
bgzip pacbio_sv.vcf
bgzip nanopore_sv.vcf
tabix pacbio_sv.vcf.gz
tabix nanopore_sv.vcf.gz
conda deactivate

spack load bcftools
bcftools stats pacbio_sv.vcf.gz > pacbio_sv.vchk
bcftools stats nanopore_sv.vcf.gz > nanopore_sv.vchk
plot-vcfstats pacbio_sv.vchk -p plots/
plot-vcfstats nanopore_sv.vchk -p plots/
```


Based on these, we have to answer the following questions:
Compare the number of detected SVs overall, and specifically, the number of ...
* Deletion (DEL)
* Duplication (DUP)
* Insertion (INS)
* Inversion (INV)
* Translocation (BND for break end)

To do this, I am going to load nano to get an initial visualization of my data, since I'm not sure how the VCF files will initially look.

```
spack load nano
nano pacbio_sv.vcf
```

Based on this, I can tell there's unique lines that describe the different categories that we're interested in. So, I've used the `grep` function with the additional `-c`, which counts the number of occurrences per line (keep in mind that if you want it to check it multiple parameters within a line, this flag will not be helpful), to pull out the values of interest. I know it's repetitive, but I'm not sure I have the brainpower for anything more elegant. 

```
grep -c '<DEL>' *pacbio_sv.vcf
grep -c '<INS>' *pacbio_sv.vcf
grep -c '<DUP>' *pacbio_sv.vcf
grep -c '<INV>' *pacbio_sv.vcf
grep -c '<BND>' *pacbio_sv.vcf
```
For the PacBio file:
* Deletion (DEL): 2000
* Duplication (DUP): 30
* Insertion (INS): 19
* Inversion (INV): 126
* Translocation (BND for break end): 0

```
grep -c '<DEL>' *nanopore_sv.vcf
grep -c '<INS>' *nanopore_sv.vcf
grep -c '<DUP>' *nanopore_sv.vcf
grep -c '<INV>' *nanopore_sv.vcf
grep -c '<BND>' *nanopore_sv.vcf
```

For the Oxford Nanopore file:
* Deletion (DEL): 1,781
* Duplication (DUP): 10
* Insertion (INS): 17
* Inversion (INV): 62
* Translocation (BND for break end): 0
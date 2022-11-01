# Assessing Quality with LongQC

We'll be using a program called `longqc` (found at GitHub at: [https://github.com/yfukasawa/LongQC](https://github.com/yfukasawa/LongQC)), with the manuscript for the package found [here](https://academic.oup.com/g3journal/article/10/4/1193/6026196).

In order to do this, we will first create a directory for our LongQC analysis. To begin, we will start in our working directory for test 3, which upon typing `pwd`, should return something along the lines of `/pickett_shared/teaching/EPP622_Fall2022/analysis_test3/<yourusername>`

```
mkdir 2_longqc
cd 2_longqc
```

Now, let's soft link our files over using our wildcard to pull over all our fastq files. 

```
ln -s ../1_reads/*.fastq
```

## Using Miniconda

If you do not have Miniconda installed, you will have to do so before running the rest of the code. We will install this in our home directory.

To install Miniconda, please visit their website and use the `wget` command for install, such as the example below.

```
wget https://repo.anaconda.com/miniconda/Miniconda3-py39_4.12.0-Linux-x86_64.sh
```

After you install Miniconda, you will then run the script by typing `bash` and then using tab-complete to fill out the name. You can type `bash M` and then tab-complete from there. That is very important to completing the install of Miniconda.

We will install LongQC to do this, per directions on their GitHub. Letters denote, assumedly, the order in which these packages need to be installed. We will do this within our 2_longqc directory.

```
a) conda install h5py
b) conda install -c bioconda pysam
c) conda install -c bioconda edlib
   conda install -c bioconda python-edlib
```

Once this is installed, we will then add minimap2.

```
cd /path/to/download/
git clone https://github.com/yfukasawa/LongQC.git
cd LongQC/minimap2-coverage && make
```

### Make a LongQC environment



## Running LongQC

Once we have LongQC installed, we will activate the environment that we just created.

```
conda activate longqc_env
```

Keep in mind you can always deactivate this with `conda deactivate`. We're going to test that this install worked by running the following line of code to get help documentation for LongQC.

```
python LongQC/LongQC/longQC.py --help
```

If that returned the help documentation, then you're good to go! Let's go ahead and run this on our samples.

```
python LongQC/LongQC/longQC.py sampleqc \
-x pb-hifi \
-p 15 \
-d \ 
-o pacbio_output \ 
microcitrus_australasica_pacbio.4.fastq
```

...and then for the Nanopore file...

```
 python LongQC/LongQC/longQC.py sampleqc \
    -x ont-rapid \
    -p 15 \
    -o ont_output \
    microcitrus_australasica_nanopore.4.fastq  
```

.. where our included arguments are the initial line with the function, `sampleqc`, drawn from python and the local install site.
> * `-x` is the type of sample we have (in this case, PacBio HiFi reads or Oxford Nanopore reads)
> * `-p` is the number of CPUs
> * `-d` is to make the minimap2 database in parallel to the other tasks
> * `-o` is the output directory
> * The final line is where our input file name goes.

Of course, you could also eventually turn this into a for loop, which would look something along the lines of what is depicted below. What this for loop essentially does is run LongQC in addition to Minimap to produce the LongQC output and, in parallel, make the Minimap database. The output file uses the base name described to save into an output directory.

> ```
>for f in *.fastq.gz
>do
>    python /sphinx_local/software/LongQC/longQC.py sampleqc \
>    -x pb-hifi \
>    -p 15 \
>    -d \ 
>    -o $f-output \ 
>    $f 
>done
> ```

Importantly, since the files types are different for the exam (Oxford Nanopore vs. PacBio HiFi), we split it into two individual runs for the LongQC analysis instead of making a for loop.

Now that we have our html files, I will rename them so that we don't have overlapping html names. Then, we will `scp` them to our local devices. Open a terminal that is connected to your local computer, and then `cd` into the directory where you would like your files to be deposited. Then, use the `scp` command to bring the files over from Sphinx.

```
scp <yourusername>@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test3/<yourusername>/2_longqc/pacbio_output/pb_web_summary.html .
scp <yourusername>@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test3/<yourusername>/2_longqc/ont_output/ont_web_summary.html .
```

Now, we can open these html files on our local devices to view the reports.

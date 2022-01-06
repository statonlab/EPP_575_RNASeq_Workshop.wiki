# Trimming Reads

Today we'll use the program **Skewer** to trim portions of sequences that have low Q scores (per-base, Phred-like quality scores). Skewer also has an effective algorithm for removing contaminating adapter sequences.

Helpful links:
- [current version of Skewer](https://github.com/relipmoc/skewer)
- [download link to full documentation](https://sourceforge.net/projects/skewer/files/skewer_manual.pdf/download)
- [publication](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-15-182)

## Note:

To illustrate the process of adapter removal, this lab is going to use a secondary dataset for purely illustrative purposes.

The first paired-end reads sample (ERR3310285) from the following project will be used for this lab's trimming exercises:  
https://www.ebi.ac.uk/arrayexpress/experiments/E-MTAB-7933/samples/

Samples were subsetted to include only the first one million sequences in each file. These samples are for today's lab only, if you're interested in applying trimming to the actual course data, the relevant methodology will be provided at the end of this page in the *Appendix* section.

## Steps:



### 1. Consider the metadata for your sequences and their library prep

Original publication for today's example dataset:  
https://onlinelibrary.wiley.com/doi/full/10.1111/tpj.14776

Illumina provides all adapter sequences:
https://support-docs.illumina.com/SHARE/AdapterSeq/illumina-adapter-sequences.pdf

**Read 1**  
AGATCGGAAGAGCACACGTCTGAACTCCAGTCA

**Read 2**  
AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT



### 2. Prepare your project directory

Go to your personal project directory.

Change to the fastqc directory in your analysis directory, then create a trimming_example subdirectory:

```
cd 1_fastqcRaw
mkdir trimming_example
cd trimming_example
```

Create symbolic links to the example datasets:

```
ln -s /pickett_centaur/project/EPP575_testrun/raw_data/trimming_example/example_*
cp /pickett_centaur/project/EPP575_testrun/raw_data/trimming_example/truseq_adapters.txt ./
```



### 3. Explore the files manually for adapters and quality

First, let's manually look to see if Illumina adapter sequences are present. Output the first 10,000 sequences of the example file using the *head* command and pipe this into the lightweight file viewer *less*

```
head -n 40000 example_1.fastq | less
```

*Why are we looking at the first 40,000 lines of the file?*

The screen should now display the reads as in a text viewer. Type the backslash key '/' to enter less's search mode and copy-paste the "Read 1" sequence from Illumina (in step 1 above)...

AGATCGGAAGAGCACACGTCTGAACTCCAGTCA

...then press Enter to search the file for this adapter. Press 'n' to progress forward through the file and 'Shift + n' to progress backwards.

Congratulations! You've found adapter contamination! Also note that most Q scores are either "I" or "F", corresponding with Phred scores 41 or 38, respectively.

*Are there any trends in where the "I"s and "F"s are positioned throughout the sequences?*

Press 'q' to escape the text viewer. Let's allow actual bioinformatic tools to perform the work for us.





### 4. Check QC before trimming

If it isn't already loaded from the previous lab section, make fastqc available:
 
```
spack load fastqc@0.11.9%gcc@8.3.1
```

Run the following:

```
mkdir example_summary
fastqc -o example_summary example_1.fastq >& example_1.fastQC.out
fastqc -o example_summary example_2.fastq >& example_2.fastQC.out
```

Alternatively, to run a for-loop on both files in the directory, we could use something like:

```
for i in example_*.fastqc; do fastqc -o fastqQC_summary $i >& $i.fastQC.out ; done
```



### 5. Run Skewer

Now that we've seen the quality metrics for our data, we'll clean it up using Skewer. Change back to your analysis directory and make a new directory for trimming along with a subdirectory for this example.

```
mkdir 2_trimming
mkdir 2_trimming/trimming_example
cd 2_trimming/trimming_example
```

Skewer is saved locally, so we won't need spack this time.

To run Skewer on the example files:

```
/pickett_centaur/software/skewer/skewer \
  -x /pickett_centaur/software/Trimmomatic-0.39/adapters/all.fa \
  -l 30 \
  ../../example_1.fastq \
  example_2.fastq \
  -o example \
  >& example.trim_output
```


### 6. Check QC after trimming



### 7. Prepare raw dataset for tomorrow's lab:

For the sake of illustration and computation, we'll use pre-trimmed files for all downstream steps. Create symbolic links in your trimming folder by running the following command:

```
ls -s <path to already trimmed files>
```

If you'd like to follow the exact steps used in preparing these files, see the *Appendix* below.



## Appendix

The following settings were used to trim the Arabidopsis data using Skewer:

```
for R1 in /pickett_centaur/project/EPP575_testrun/raw_data/*_1.fastq
do
	R2=`sed 's/_1/_2/' <(echo $R1)`
	BASE=$( basename $R1 | sed 's/_1.fastq//g')
	echo "R1 $R1"
	echo "R2 $R2"
	echo "BASE $BASE"

	/pickett_centaur/software/skewer/skewer \
		-x /pickett_centaur/software/Trimmomatic-0.39/adapters/all.fa \
		-l 30 \
		$R1 \
		$R2 \
		-o $BASE \
		>& $BASE.trim_output &
done
```

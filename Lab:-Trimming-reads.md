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

Samples were subsetted to include only the first one million sequences in each file.

## Steps:

### 1. Consider the metadata for your sequences and their library prep

Illumina provides all adapter sequences:
https://support-docs.illumina.com/SHARE/AdapterSeq/illumina-adapter-sequences.pdf

**Read 1**  
AGATCGGAAGAGCACACGTCTGAACTCCAGTCA

**Read 2**  
AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT

### 2. Go to your project directory

```
cd <path to your project>
```

### 3. Investigate files manually

First, let's manually look to see if Illumina adapter sequences are present. Output the first 1,000 sequences of the example file using the *head* command and pipe this into the lightweight file viewer *less*

```
head -n 4000 <file> | less
```

### 4. Check QC before trimming

### 5. Run Skewer

### 6. Check QC after trimming

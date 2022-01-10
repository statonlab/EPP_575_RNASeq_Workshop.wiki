# **Lab 3: Read Mapping**

Trim Reads are Mapped onto the Reference Genome
The adaptors are clipped and the low quality reads are filtered out before mapping them to genomic regions to identify aligned genes.

## SOFTWARE
[STAR - Spliced Transcripts Alignment to a Reference STAR2.5.3 manual](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3530905/)

## **Mapping Reads with STAR**
Aligning reads with STAR is a two-step process:
* Create a Genome Index: Star creates an indexed genome using reference genome (Fasta Files) and annotations (GFF file). The indexes created are used in the second step of this process. For every new genome and annotation combination, new indexes needs to be creeated.
* Aligning Reads: This step involves using genome indexes files in combination with RNA-seq sequences (FASTA or FASTQ). STAR will map reads to the genome and generate outputs with alignment file (SAM/BAM), mapping summary statistics, splice junctions, unmapped reads, signal (wiggle) tracks etc.

## **Running STAR**
1. Make a folder to store index files

`mkdir Star_index`

2. Generation of Index Files: Input files (Reference Genome) and (Annotation)

```
STAR \
--runMode genomeGenerate \
--genomeDir ./Star_index \
--genomeFastaFiles /pickett_centaur/project/EPP575_testrun/reference_genome/Athaliana_447_TAIR10.fa \
--runThreadN 4 \
--sjdbGTFfile /pickett_centaur/project/EPP575_testrun/reference_genome/Athaliana_447_Araport11.gene_exons.gff3 \
--sjdbGTFtagExonParentTranscript Parent \
--sjdbOverhang -1
```


3. Mapping Reads to Reference Genome

```
STAR \
 --genomeDir ./Star_index \
 --readFilesIn /pickett_centaur/project/EPP575_testrun/analysis/2a_trimming/SRR17062759-trimmed-pair1.fastq pickett_centaur/project/EPP575_testrun/analysis/2a_trimming/SRR17062759-trimmed-pair2.fastq \
 --runThreadN 4 \
 --outFileNamePrefix ./SRR17062759 \
 --outSAMtype BAM SortedByCoordinate
```


## **Output Formats**

The BAM alignment file is binary in nature and is not readable by humans. Convert the BAM file to SAM file (human readable form) by  using SAMTOOLS:

`samtools view -h SRR17062759.Aligned.sortedByCoord.out.bam > SRR17062759.Aligned.sortedByCoord.out.sam`

## **Running STAR in a loop**

Useful when multiple RNA-seq data needs to be run.

```
for R1 in /pickett_centaur/project/EPP575_testrun/analysis/2a_trimming/*pair1.fastq
do
        R2=`sed 's/pair1/pair2/' <(echo $R1)`
        BASE=$( basename $R1 | sed 's/-trimmed-pair1.fastq*//g')
        echo "R1 $R1"
        echo "R2 $R2"
        echo "BASE $BASE"

        /pickett_centaur/software/STAR/STAR \
                --genomeDir /pickett_centaur/project/EPP575_testrun/reference_genome \
                --readFilesIn $R1 $R2 \
                --runThreadN 2 \
                --outSAMtype BAM SortedByCoordinate \
                --limitBAMsortRAM 13905678955 \
                --outFileNamePrefix $BASE. &
done
```

The BAM output can be viewed graphically using [IGV (Integrative Genomics Viewer)](https://software.broadinstitute.org/software/igv/)





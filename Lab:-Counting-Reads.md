# Counting Reads

Today we'll use the program **HTSeq** to count the number of reads mapped to individual genes in our reference genome.

Helpful links:
- [HTSeq documentation](https://htseq.readthedocs.io/en/master/)

The general inputs for HTSeq are as follows:
* --format=    specify alignment file type (e.g. "bam")
* --order=    tell htseq the manner in which the alignment file has been sorted (e.g. "pos")
* --stranded=    count reads dependent on forward/reverse strand-specific orientation (defaut: "no")
* --type=    the gff3/gtf feature to count by (e.g. "gene")
* --idattr=    the gff3/gtf column feature used to group the desired *type*

## Note:

HTSeq allows for highly customizable count approaches for many data types. Depending on the library, you may need to adjust these arguments. If in doubt, read the docs.

# Steps:

## 1. Load HTSeq using spack

```
spack load py-htseq@0.11.2%gcc@8.3.1
```

Make sure htseq-count is functional

```
htseq-count --help
```



## 2. Prepare a counts directory

Change to your analysis directory and run the following:

```
mkdir 4_featureCount
cd 4_featureCount
```



## 3. Run HTseq 

```
for bam in /pickett_centaur/project/EPP575_testrun/analysis/3_readAlignment/*.bam
do
	base=$( basename $bam | sed 's/.Aligned.sortedByCoord.out.bam//g')

	echo "bam $bam"
	echo "base $base"

	htseq-count \
		--format=bam \
		--order=pos \
		--stranded=no \
		--type=gene \
		--idattr=ID \
		$bam \
		/pickett_centaur/project/EPP575_testrun/reference_genome/Athaliana_447_Araport11.gene_exons.gff3 \
		>$base.counts.txt
		2> $base.out

done
```


## Appendix
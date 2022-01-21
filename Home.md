# Welcome to the EPP 575 RNA Sequencing Workshop wiki!
The purpose of this wiki page is to provide a resource for students and instructors for the Introduction to Linux and RNASeq Workshop.

Catalog Information: EPP 575

Dates: January 13-14 and 18-21, 9 am to 11:30 am

Location: Ag Campus, PBB 160

For registered students, please review [the syllabus](https://github.com/statonlab/EPP_575_RNASeq_Workshop/blob/main/EPP531-2022-RNASeq-syllabus-version2.pdf), which contains important information on **attendance and grading.**

## Modality - Zoom/Videos
Everything is now on Zoom. The instructor has emailed the link out to everyone, please email if you need it to be resent.


We will host recordings of all classes for anyone who is unable to attend class or wishes to review the material at a later time. The recordings of the classes will be posted below.

## Introduction
This one-credit course meets over a period of two weeks. The overall goal of the section is to provide an introduction to computational analysis of RNA sequencing data. The first two classes, taught on January 13 and 14, 2022, cover the basics of command line programming on UTIA’s Computational Resources server. The remainder of the course, taught from January 18 to 21, 2022, utilizes these basics in analyzing RNA sequencing data. Basic steps such as quality assessment, read mapping, and differential expression analysis will be covered.

## Software
We will use the following software in this class to process mRNA reads. While we picked what we consider to be respected community standards, each step of the pipeline has many viable alternatives, as we will discuss during the class.

* [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) - Examine read quality metrics
* [Skewer](https://github.com/relipmoc/skewer) - Trim adapters and low quality bases from reads
* [STAR](https://github.com/alexdobin/STAR) - Map reads to reference genome
* [samtools](http://www.htslib.org/) - Manipulate sam/bam files, light weight alignment viewer
* [IGV](https://www.broadinstitute.org/igv/) - Sophisticated alignment viewer
* [HTseq-count](http://www-huber.embl.de/users/anders/HTSeq/doc/count.html) - Quantify reads per feature (ie gene)
* [DESeq2](http://www.bioconductor.org/packages/release/bioc/html/DESeq2.html) - Statistical testing of differential gene expression
* [BLAST](http://www.ncbi.nlm.nih.gov/BLAST/blast_program.shtml) - Search reads against a sequence database for sequence similarity 

## Prerequisites
It is strongly recommended that everyone have:

* Basic Linux experience.
* Basic R experience.
* An understanding of RNA from a biological standpoint and RNA sequencing from a laboratory perspective.

**Students are responsible for bringing their laptops to class each day.**

## Instructors
This course has been designed and will be taught by a group of students, staff, and faculty at UT:
* [Meg Staton](http://taes.utk.edu/dynamic/show_person.asp?which=6491), Assistant Professor, Entomology and Plant Pathology
* Matthew Huff, Research Associate in Bioinformatics, Entomology and Plant Pathology
* Lav Yadav, Postdoctoral Scholar, Entomology and Plant Pathology
* Tara Rickman, Research Associate, Entomology and Plant Pathology
* Ryan Kuster, PhD student in Entomology and Plant Pathology
* Trinity Hamm, PhD student in Entomology and Plant Pathology

## Code of Conduct
We value the participation of every member of the scientific community and want all attendees to have an enjoyable and fulfilling experience. Accordingly, all attendees are expected to show respect and courtesy to others. Any concerns should be emailed directly to Meg Staton.

## Course data
This course will utilize publicly available data associated with _Arabidopsis thaliana_, a well-understood model organism.

## Schedule

### Day 1: Thursday, Jan. 13

Goals:
* Understand grading and learning environment for the course
* Have a working account on Centaur and access to the class project directory
* Develop (or review) basic usage of the Linux command line

|**Material**|**Instructor**|
|:-|:-|
|9:00am - Attendance and [Introductory Slides](https://docs.google.com/presentation/d/1mCuFq-3ehMl1Qnraxt3Yb9o0xiF7bldK/edit?usp=sharing&ouid=117671002449312371819&rtpof=true&sd=true) and [Syllabus](https://github.com/statonlab/EPP_575_RNASeq_Workshop/blob/main/EPP531-2022-RNASeq-syllabus-version1.pdf) Overview|Meg|
|9:30am - Log in and start [[Get Set Up]], [Software Carpentry Lesson 1 - Intro to the Shell](https://swcarpentry.github.io/shell-novice/01-intro/index.html)|Meg|
|9:40am - [Software Carpentry Lesson 2 - Navigating Files and Directories](https://swcarpentry.github.io/shell-novice/02-filedir/index.html)|Meg|
|10:15am - 10 minute break||
|10:25am -[Software Carpentry Lesson 3 - Working with Files and Directories](https://swcarpentry.github.io/shell-novice/03-create/index.html) with [Practice Questions](https://docs.google.com/presentation/d/10qFkfx7X5FbBFqaivduBdNSgbAHJOv0-/edit?usp=sharing&ouid=110261584076592302784&rtpof=true&sd=true)|Trinity (Backup: Meg)|

Homework:
* Create a file using the 'touch' command that is named yourusername.txt. Take a screenshot of your terminal and send it to Meg and Matt via email or slack.

[Recording of the class session.](https://drive.google.com/file/d/1RsECOoIZHkLCoqIiQ3Ym0cn6dfqeV70r/view?usp=sharing) - This is hosted via google drive.


---

### Day 2: Friday, Jan. 14

Goals:
* Understand the power and utility of high performance computational systems by seeing a BLAST example
* Become comfortable moving around in a Linux filesystem

|**Material**|**Instructor**|
|:-|:-|
|9:00am - [Directory Organization and Lab Notebooks](https://docs.google.com/presentation/d/1Bppfe7DyC_fBkuV5oA7v0BDEIHPXrST2VswJ8T7RUoQ/edit?usp=sharing)|Meg|
|9:20am - Finish [Software Carpentry Lesson 3 - Working with Files and Directories](https://swcarpentry.github.io/shell-novice/03-create/index.html) with [Practice Questions](https://docs.google.com/presentation/d/10qFkfx7X5FbBFqaivduBdNSgbAHJOv0-/edit?usp=sharing&ouid=110261584076592302784&rtpof=true&sd=true) |Trinity|
|9:45am - Break||
|10:00am - [ISAAC - the High Performance Cluster for UT](https://docs.google.com/presentation/d/1UanBCDoDeeOulN5h5HjMFb69f7h2oLvQ/edit?usp=sharing&ouid=117671002449312371819&rtpof=true&sd=true) |Victor Hazelwood, Director of High Performance & Scientific Computing (HPSC) |
|10:30am - Lab: [[BLAST]] and Transferring Files - [SCP Slides](https://docs.google.com/presentation/d/1gJOOzGhdVwn3jUeuOF0603mncbMhH1NN/edit?usp=sharing&ouid=117671002449312371819&rtpof=true&sd=true) and [[SCP Lab]]|Meg|
|11:00am - [Software Carpentry Lesson 4 - Pipes and Filters](https://swcarpentry.github.io/shell-novice/04-pipefilter/index.html)|Meg|

Homework:
* TBD

[Recording of the class session.](https://drive.google.com/file/d/1YfNQcw7ZcnUZ257y-K_TrIJNGgWKHGlq/view?usp=sharing)

---

### Day 3: Tuesday, Jan. 18

Goals:
* Understand why quality assessment of reads matters and what metrics are important
* Understand the reasons why read trimming may be needed and when it isn't
* Learn to perform quality assessment and trimming of reads

|**Material**|**Instructor**|
|:-|:-|
|9:00am - Lab: [[BLAST]] and Transferring Files - [SCP Slides](https://docs.google.com/presentation/d/1gJOOzGhdVwn3jUeuOF0603mncbMhH1NN/edit?usp=sharing&ouid=117671002449312371819&rtpof=true&sd=true) and [[SCP Lab]]|Meg|
|9:30am - [Slides: Introduction to RNA Sequencing](https://docs.google.com/presentation/d/1S4AODKBJ0SsOF6EaO-i9_CfdL1wP16a3qz6XFv-LIQs/edit?usp=sharing)|Matt|
|Discuss FASTQ/FASTA formats, paired-end vs single-end|Matt|
|10 minute break||
|10:00am - [[Lab: Quality Assessment]] (FastQC/MultiQC)|Matt|
|10:40am - [Slides: Trimming](https://docs.google.com/presentation/d/1c4WDoSgBcs-GThq7JiBLxQ9DwKzDtVeM_XwrrAt4nNY/edit?usp=sharing)|Ryan|
|11:00am - [[Lab: Trimming reads]]|Ryan|

Homework:
* Quality Assessment: Send the file labeled EPP575_raw_multiqc_report.html to mstaton1@utk.edu and mhuff10@utk.edu. This file must contain quality assessment information of both read pairs for sample SRR17062759.
* Trimming Reads: Comment on the differences you find in the FastQC html reports on the 'trimming_example' data before and after trimming with Skewer. Send a brief summary (5 sentences or fewer) to mstaton1@utk.edu and mhuff10@utk.edu.

[Recording of the class session.](https://drive.google.com/file/d/1mncyMhybcVFnmgkBxOj5X2Tb9dlkyGxs/view?usp=sharing)

---

### Day 4: Wednesday, Jan. 19

Goals:
* Understand the general algorithm behind read mapping and how to use a read mapping software program on the command line
* Apply basic principles of experimental design to evaluate a transcriptome project
* Visualize reads mapped to a genome and use that visualization to evaluate if read mapping was successful

|**Material**|**Instructor**|
|:-|:-|
|9:00am - [Slides: Read Mapping](https://docs.google.com/presentation/d/15hdlq9HQhrWFPXNj6coh3CZMivdwErv1/edit?usp=sharing&ouid=109555527566570618682&rtpof=true&sd=true)|Lav|
|Discuss GFF3 format||
|9:30am - [[Lab: Read mapping]] (STAR)||
|As reads map, Slides discussing SAM/BAM/CRAM formats||
|10 minute break||
|10:30 - [Slides: Visualizing Mapped Reads](https://docs.google.com/presentation/d/1O7Kam6KYF8OevYurgDSqqEItrksIJMUN5Mfyte-45Pw/edit?usp=sharing)|Matt|
|11:00 - [[Lab: Visualization]] (IGV)||

Homework:
* Search for MAX2's position in IGV, take a screenshot of the whole screen, and send this screenshot to mstaton1@utk.edu and mhuff10@utk.edu.

[Recording of the class session.](https://drive.google.com/file/d/1NxShxc_unVVByV68qnw6pQrDh6PRTbP0/view?usp=sharing)

---

### Day 5: Thursday, Jan. 20

Goals:
* Learn the steps involved in converting mapped reads into gene expression data
* Apply htseq to our mapped data and produce read counts necessary for gene expression analysis
* Consider automation of the approaches learned so far in this course

|**Material**|**Instructor**|
|:-|:-|
|9:00am - [Slides: Counting Reads](https://docs.google.com/presentation/d/1CA4MJvokRtB1rw7tG3-42XbQsq2niXo4VLb3tsweP-I/edit?usp=sharing)|Ryan|
|9:15am - [[Lab: Counting Reads]] (HTSeq-count)|Ryan|
|9:30am - [Slides: Transcriptome Project Design](https://docs.google.com/presentation/d/1RQQjiyLZhAk2T-5CsuwQiyUNSAxAQKewjBF8J0eWF6U/edit?usp=sharing) (Slides 1-17)|Matt|
|10 minute break||
|10:15am - [Slides: Scaling Up Processes (Optional)](https://docs.google.com/presentation/d/12WJ__Ac-ywsz-qH9tMlVfpO8X2GDBVVqSBkytL4tu1k/edit?usp=sharing)|Matt|
|11:00am - [UTIACR Calendar and RClone](https://docs.google.com/presentation/d/1RQQjiyLZhAk2T-5CsuwQiyUNSAxAQKewjBF8J0eWF6U/edit?usp=sharing) (Slides 18-26)|Matt|

Homework:
* Send the first 20 lines of the Counts file to mstaton1@utk.edu and mhuff10@utk.edu.

Additional training on For Loops: [Software Carpentry](https://swcarpentry.github.io/shell-novice/05-loop/index.html).

[Recording of the class session.](https://drive.google.com/file/d/13vmtM9W7TRKf0So-jh32SFxiV9wD_tIe/view?usp=sharing)

---

### Day 6: Friday, Jan. 21

Goals:
* Become comfortable with the concept of read normalization
* Apply DESeq2 to count data to detect significant changes in gene expression
* Visualize gene expression patterns across samples
* Gain intuition on networks of gene interactions using gene ontology (GO)

|**Material**|**Instructor**|
|:-|:-|
|9:00am - [Slides: DESeq2 Differential Expression analysis](https://docs.google.com/presentation/d/1FfzvZ8hrnQNC4LtZHfcvhBXS6bBKqkMPcsktJ-xLXzE/edit?usp=sharing)|Matt and Lav|
|9:30am - [[Lab: Identify Differentially Expressed Genes]] (DESeq2)||
|10 minute break||
|10:45am - [Slides: GO Enrichment](https://docs.google.com/presentation/d/19YyfyeHYFZQyP9W-dZ4vUVW51iEUbWPy/edit?usp=sharing&ouid=115822247673795072493&rtpof=true&sd=true); [[Lab: agriGO analysis]] |Tara|
|11:15am - Closing thoughts||

Homework:
* DESeq2: Provide a list of the 12 most differentially expressed genes.
* AgriGO: How many significant GO terms are reported in the agriGO analysis? Send your response to mstaton1@utk.edu and mhuff10@utk.edu.

[Recording of the class session.](https://drive.google.com/file/d/1Y_HUmKlBkPHnEB5Q5xJ4ChZJavvznG9g/view?usp=sharing)

---

## Previous course materials

[2019 RNASeq Workshop Homepage](https://github.com/statonlab/rnaseq_workshop/wiki)
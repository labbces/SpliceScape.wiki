
The **Reads Mapping** step is crucial in aligning sequencing reads to the reference genome. This ensures accurate identification of genomic features and facilitates splicing analyses. The pipeline employs [STAR](https://github.com/alexdobin/STAR), a splice-aware aligner optimized for RNA sequencing data.

The Reads Mapping step consists of two main processes:

1. **Genome Indexing** – The pipeline generates a genome index using STAR --runMode genomeGenerate. This is a prerequisite for efficient read alignment.
2. **Read Alignment** – The sequencing reads are mapped to the indexed genome using STAR, producing sorted BAM files and their respective indexes.

A detailed breakdown of these processes is provided below.

## 1. Genome Indexing
The `genomeGenerateSTAR` process generates a genome index, which is required for the read alignment step. This index allows STAR to efficiently map reads to the genome. The `--outSAMstrandField intronMotif` option is used because splicing analysis SGSeq tool requires the XS
strand attribute, however it suppress alignments that have undefined strand. This process runs only once.

*** TO-DO: Check number of alignments that have undefined strand.**

* **Input/Output:**

| Category               | Requirements                                            |
|------------------------|---------------------------------------------------------|
| **Input**              | Reference genome (FASTA), genome annotation (GTF/GFF) |
| **Output**             | STAR genome index directory        |


* **Requirements:**

| Category               | Requirements                                            |
|------------------------|---------------------------------------------------------|
| **Software**           | STAR                                               |
| **Dependencies**           | Sufficient RAM and storage for index generation                                               |


* **Arguments:**

| Argument          | Function                                                                 | Required | Example          |
|-------------------|--------------------------------------------------------------------------|----------|------------------|
| `--genomeFasta`          | Path to the reference genome in FASTA format. | Yes      | `genome.fa` |
| `--genomeGFF`           | Path to the genome annotation file (GTF/GFF). | Yes       | `annotation.gff`     |
| `--threads`       | Number of threads for STAR. | Yes       | 16   |
| `--species`       | Species identifier for output directory. | Yes       | `Arabidopsis_thaliana`   |



## 2. Read Alignment
The `mappingSTAR` process maps sequencing reads to the reference genome using the STAR aligner. The output includes sorted BAM files and their corresponding index files.

* **Input/Output:**

| Category               | Requirements                                            |
|------------------------|---------------------------------------------------------|
| **Input**              | FASTQ files, STAR genome index directory |
| **Output**             | Sorted BAM files, BAM index files        |


* **Requirements:**

| Category               | Requirements                                            |
|------------------------|---------------------------------------------------------|
| **Software**           | STAR, Samtools                                               |
| **Dependencies**           | Sufficient RAM and storage for index generation                                               |


* **Arguments:**

| Argument          | Function                                                                 | Required | Example          |
|-------------------|--------------------------------------------------------------------------|----------|------------------|
| `--reads1`          | Path to the first paired-end FASTQ file. | Yes      | `sample_R1.fastq.gz` |
| `--reads2`           | Path to the second paired-end FASTQ file. | Yes       | `sample_R2.fastq.gz`     |
| `--genomeDir`       | Path to the STAR genome index directory. | Yes       | `Arabidopsis_thaliana`   |
| `--threads`       | Number of threads for STAR. | Yes       | 16   |
| `--species`       | Species identifier for output directories. | Yes       | Arabidopsis_thaliana   |
| `--sra_accession`       | SRA accession ID for logging. | Yes       | SRR1111111   |



***

[Next step: Splicing Analysis](https://github.com/labbces/SplicingLandscapeGrasses/blob/reads_processing/reads_processing/bin/download_from_json.py)
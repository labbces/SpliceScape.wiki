# **Downloading Reads**  

The **Downloading Reads** step is part of the initial stages of the pipeline, responsible for retrieving sequencing data from public repositories. This stage ensures that raw reads are correctly obtained and prepared for downstream processing. The pipeline follows a structured approach:  

1. **Retrieving metadata** – Using `ffq`, the pipeline fetches metadata from the SRA database, including FTP download links and integrity-checking information (MD5 hashes).  
2. **Downloading reads** – The script [download_from_json.py](https://github.com/labbces/SplicingLandscapeGrasses/blob/reads_processing/reads_processing/bin/download_from_json.py) uses this metadata to download the sequencing reads from FTP servers, verifying file integrity by comparing MD5 hashes. If a download fails after multiple attempts, the corresponding SRA accession is logged for troubleshooting.  
3. **Cleaning reads** – The raw sequencing reads are pre-processed using **BBDuk**, which removes adapters, low-quality bases, and contaminants, ensuring high-quality input for downstream analyses.  

A detailed explanation for these steps is provided below.

## 1. Retrieving metadata
The `getReadFTP` process is responsible for obtaining sequencing run metadata from the **SRA (Sequence Read Archive)** database. This step fetches essential information, including FTP links for downloading sequencing reads, ensuring that the pipeline has the necessary data to proceed.  

* **Input/Output:**

| Category               | Requirements                                            |
|------------------------|---------------------------------------------------------|
| **Input**              | SRR accession |
| **Output**             | JSON file containing FTP links and MD5 checksums for FASTQ files and respective SRR accession        |


* **Requirements:**

| Category               | Requirements                                            |
|------------------------|---------------------------------------------------------|
| **Software**           | Python 3, ffq                                               |


* **Arguments:**

| Argument          | Function                                                                 | Required | Example          |
|-------------------|--------------------------------------------------------------------------|----------|------------------|
| `--json`          | Path to the JSON file containing FTP links and MD5 checksums for FASTQ files. | Yes      | `ffq_output.json` |
| `--sra`           | Optional SRA accession. If not provided, it will be extracted from the JSON file. | No       | `SRR1156953`     |
| `--verbose`       | Optional flag to enable detailed status messages during the download process. | No       | (no argument)    |


## 2. **Downloading reads**
The `downloadReadFTP` process uses [download_from_json.py](https://github.com/labbces/SplicingLandscapeGrasses/blob/reads_processing/reads_processing/bin/download_from_json.py) Python script to download FASTQ files from URLs specified in a JSON file. It verifies the integrity of each downloaded file by checking its MD5 checksum against expected values. The script handles retries for failed downloads and logs any SRA accessions with download issues to a file named failed2download.txt. It can be run with optional verbosity for detailed status messages.

* **Input/Output:**

| Category               | Requirements                                            |
|------------------------|---------------------------------------------------------|
| **Input**              | JSON file with FTP links and MD5 checksums, optional SRA accession |
| **Output**             | FASTQ files, `failed2download.txt` log file and respective SRR accession           |


* **Requirements:**

| Category               | Requirements                                            |
|------------------------|---------------------------------------------------------|
| **Software**           | Python 3                                               |
| **Python Libraries**   | `json`, `argparse`, `os`, `subprocess` (included in the Python standard library) |
| **Dependencies**       | `wget` (for downloading files), `md5sum` (for checksum verification) |

* **Arguments:**

| Argument          | Function                                                                 | Required | Example          |
|-------------------|--------------------------------------------------------------------------|----------|------------------|
| `--json`          | Path to the JSON file containing FTP links and MD5 checksums for FASTQ files. | Yes      | `ffq_output.json` |
| `--sra`           | Optional SRA accession. If not provided, it will be extracted from the JSON file. | No       | `SRR1156953`     |
| `--verbose`       | Optional flag to enable detailed status messages during the download process. | No       | (no argument)    |

* **Run example:**

```
python3 download_from_json.py --json ffq_output.json --sra "SRR1156953" --verbose
```

### Errors
```
```

### Acknowledgment
This script is based on the work developed in [nextflow_practice](https://github.com/SantosRAC/nextflow_practice).

## 3. **Cleaning reads**
The `runBBDuK` process is responsible for quality filtering and adapter trimming of the sequencing reads using **BBDuk**, a tool optimized for removing contaminants, low-quality bases, and adapter sequences. This step ensures that only high-quality reads proceed to the mapping stage.  

* **Input/Output:**

| Category               | Requirements                                            |
|------------------------|---------------------------------------------------------|
| **Input**              | FASTQ files, BBDuk trimq flag value, BBDuk trimq flag value, BBMAap Adapters.fa file to use as rref |
| **Output**             | Cleaned FASTQ files and respective SRR accession           |

* **Requirements:**

| Category               | Requirements                                            |
|------------------------|---------------------------------------------------------|
| **Software**           | Python 3, BBDuk                                               |
| **Files**       | BBMap Adapters.fa |



***

[Next step: Reads Mapping](https://github.com/labbces/SplicingLandscapeGrasses/blob/reads_processing/reads_processing/bin/download_from_json.py)
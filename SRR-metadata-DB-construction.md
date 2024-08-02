
# Scripts
## [get_metadata.py](https://github.com/labbces/SplicingLandscapeGrasses/blob/metadata/metadata/get_metadata.py)
The Python script [get_metadata.py](https://github.com/labbces/SplicingLandscapeGrasses/blob/metadata/metadata/get_metadata.py) is used to retrieve sequence metadata from the NCBI's SRA (Sequence Read Archive) database and store it in a SQLite database. It allows specifying search filters such as species and library layout (PAIRED or SINGLE) and can export lists of SRA identifiers to text files.

* **Requirements:**

| Category               | Requirements                                            |
|------------------------|---------------------------------------------------------|
| **Python**             | Python 3                                                |
| **Standard Libraries** | `argparse`, `time`, `sqlite3`, `xml.etree.ElementTree`, `datetime`, `os` |
| **External Libraries** | `requests`, `beautifulsoup4`, `biopython`               |
| **Internet Connection** | Required to access the NCBI API and Google Scholar      |
| **Valid Email**        | Necessary to use the NCBI Entrez API                    |



* **Arguments:**

| Argument                     | Function                                                          | Required | Example                                             |
|------------------------------|-------------------------------------------------------------------|----------|-----------------------------------------------------|
| `-v`, `--version`            | Displays the script version                                       | False    | `-v`                                                |
| `--verbose`                  | Enables verbose output                                            | False    | `--verbose`                                         |
| `--summary`                  | Displays summary statistics                                       | False    | `--summary`                                         |
| `-e`, `--email`              | Specifies the user email                                          | True     | `-e user@example.com`                               |
| `-sp`                        | Specifies the species name                                        | True     | `-sp Setaria viridis`                               |
| `-ll`                        | Specifies the library layout (SINGLE or PAIRED)                   | True     | `-ll PAIRED`                                        |
| `--database`                 | Specifies the SQLite3 database file                               | True     | `--database database.db`                            |
| `--max_n_ids`                | Sets the maximum number of identifiers to return                  | False    | `--max_n_ids 1000`                                  |
| `--srr_list_out`             | Outputs the list of SRA accessions filtered by species and layout | False    | `--srr_list_out sra_accessions.txt`                 |
| `--srr_list_out_with_pmid`   | Outputs the list of SRA accessions with associated PMIDs          | False    | `--srr_list_out_with_pmid sra_accessions_with_pmid.txt` |


* **Run example:**

```
python3 "/home/LandscapeSplicingGrasses/SplicingLandscapeGrasses/metadata/get_metadata.py" -e test@gmail.com -sp "Setaria italica" -ll PAIRED --database database.db --verbose --max_n_ids 100000
```

### Errors
```
NewConnectionError('<urllib3.connection.HTTPSConnection object at 0x2acd3c2b37f0>: Failed to establish a new connection: [Errno -3] Temporary failure in name resolution'))
```


## [metadata_plots.R](https://github.com/labbces/SplicingLandscapeGrasses/blob/metadata/metadata/metadata_plots.R)
[metadata_plots.R](https://github.com/labbces/SplicingLandscapeGrasses/blob/metadata/metadata/metadata_plots.R)

* **Requirements:**

| Category               | Requirements                                            |
|------------------------|---------------------------------------------------------|
| Packages               | `ggplot2`                                               |

* **Output:**

ING            |  PORT
:-------------------------:|:-------------------------:
| ![](https://github.com/labbces/SplicingLandscapeGrasses/blob/metadata/images/1_TotalSRADatasets_ING.png) | ![](https://github.com/labbces/SplicingLandscapeGrasses/blob/metadata/images/1_TotalSRADatasets_PORT.png)



***


## [get_metadata_PacBio.py](https://github.com/labbces/SplicingLandscapeGrasses/blob/metadata/metadata/get_metadata_PacBio.py)
The Python script [get_metadata_PacBio.py](https://github.com/labbces/SplicingLandscapeGrasses/blob/metadata/metadata/get_metadata_PacBio.py) is used to retrieve sequence metadata from the NCBI's SRA (Sequence Read Archive) database and store it in a SQLite database. It allows specifying search filters such as species and library layout (PAIRED or SINGLE) and can export lists of SRA identifiers to text files. This script was modified to retrieve only PacBio data.

* **Requirements:**

| Category               | Requirements                                            |
|------------------------|---------------------------------------------------------|
| **Python**             | Python 3                                                |
| **Standard Libraries** | `argparse`, `time`, `sqlite3`, `xml.etree.ElementTree`, `datetime`, `os` |
| **External Libraries** | `requests`, `beautifulsoup4`, `biopython`               |
| **Internet Connection** | Required to access the NCBI API and Google Scholar      |
| **Valid Email**        | Necessary to use the NCBI Entrez API                    |



* **Arguments:**

| Argument                     | Function                                                          | Required | Example                                             |
|------------------------------|-------------------------------------------------------------------|----------|-----------------------------------------------------|
| `-v`, `--version`            | Displays the script version                                       | False    | `-v`                                                |
| `--verbose`                  | Enables verbose output                                            | False    | `--verbose`                                         |
| `--summary`                  | Displays summary statistics                                       | False    | `--summary`                                         |
| `-e`, `--email`              | Specifies the user email                                          | True     | `-e user@example.com`                               |
| `-sp`                        | Specifies the species name                                        | True     | `-sp Setaria viridis`                               |
| `-ll`                        | Specifies the library layout (SINGLE or PAIRED)                   | False     | `-ll PAIRED`                                        |
| `--database`                 | Specifies the SQLite3 database file                               | True     | `--database database.db`                            |
| `--max_n_ids`                | Sets the maximum number of identifiers to return                  | False    | `--max_n_ids 1000`                                  |
| `--srr_list_out`             | Outputs the list of SRA accessions filtered by species and layout | False    | `--srr_list_out sra_accessions.txt`                 |
| `--srr_list_out_with_pmid`   | Outputs the list of SRA accessions with associated PMIDs          | False    | `--srr_list_out_with_pmid sra_accessions_with_pmid.txt` |


* **Run example:**

```
python3 "/home/LandscapeSplicingGrasses/SplicingLandscapeGrasses/metadata/get_metadata_PacBio.py" -e test@gmail.com -sp "Setaria italica" --database database.db --verbose --max_n_ids 100000
```

### Errors
```
```


## [metadata_plots_PacBio.R](https://github.com/labbces/SplicingLandscapeGrasses/blob/metadata/metadata/metadata_plots_PacBio.R)
[metadata_plots_PacBio.R](https://github.com/labbces/SplicingLandscapeGrasses/blob/metadata/metadata/metadata_plots_PacBio.R)

* **Requirements:**

| Category               | Requirements                                            |
|------------------------|---------------------------------------------------------|
| Packages               | `ggplot2`                                               |

* **Output:**

ING            |  PORT
:-------------------------:|:-------------------------:
| ![](https://github.com/labbces/SplicingLandscapeGrasses/blob/metadata/images/1_TotalSRADatasetsPacBio_ING.png) | ![](https://github.com/labbces/SplicingLandscapeGrasses/blob/metadata/images/1_TotalSRADatasetsPacBio_PORT.png)



***

## [filter_metadata.py](https://github.com/labbces/SplicingLandscapeGrasses/blob/metadata/metadata/filter_metadata.py)

The Python script [filter_metadata.py](https://github.com/labbces/SplicingLandscapeGrasses/blob/metadata/metadata/filter_metadata.py) is used to filter the metadata in an SQLite3 database generated by the [get_metadata.py](https://github.com/labbces/SplicingLandscapeGrasses/blob/metadata/metadata/get_metadata.py) script. It allows filtering based on read length, specific column values, and strand information, and then stores the filtered results in a new table.

* **Requirements:**

| Category               | Requirements                                            |
|------------------------|---------------------------------------------------------|
| **Python**             | Python 3                                                |
| **Standard Libraries** | `argparse`, `sqlite3`, `sys`                            |
| **External Libraries** | None                                                    |

* **Arguments:**

| Argument                     | Function                                                          | Required | Example                                             |
|------------------------------|-------------------------------------------------------------------|----------|-----------------------------------------------------|
| `-db`, `--database`          | Specifies the SQLite3 database file generated by get_metadata.py   | True     | `-db database.db`                                   |
| `-l`, `--read_length`        | Filter by read length                                             | False    | `-l 100.0`                                          |
| `-f`, `--filters`            | Filter rows where specified columns are not empty                 | False    | `-f pmid species_cultivar`                          |
| `-s`, `--strand`             | Filter rows where strand_info is PAIRED, SINGLE, or NULL           | False    | `-s PAIRED`                                         |
| `--verbose`                  | Enables verbose output                                            | False    | `--verbose`                                         |

* **Run example:**

```
python3 "/home/LandscapeSplicingGrasses/SplicingLandscapeGrasses/metadata/filter_metadata.py" -db database.db -l 100 -f pmid species_cultivar -s SINGLE NULL --verbose
```

### Errors
```
```

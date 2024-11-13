# SGSeq.R

## [SGSeq.R](link)
Este script utiliza a ferramenta SGSeq para analisar eventos de splicing a partir de dados de RNAseq mapeados, gerando uma saída em formato BED com eventos específicos para cada amostra (run). O objetivo é possibilitar que pesquisadores obtenham dados úteis para investigar o impacto do splicing em diferentes amostras, especialmente em bancos de dados públicos.

### Requirements

| Category     | Requirements                                                        |
|--------------|---------------------------------------------------------------------|
| R Packages   | `SGSeq`, `txdbmaker`, `GenomicFeatures`, `DBI`, `RSQLite`           |
| Database     | SQLite database file generated with [`get_metadata.py`](https://github.com/labbces/SplicingLandscapeGrasses/blob/main/metadata/get_metadata.py)  |
| GFF File     | GFF3 annotation file, ideally from Phytozome format                 |

### Splicing Events Identified

Os eventos de splicing identificados pelo script incluem:
- **SE**: Skipped Exon
- **S2E**: Two Consecutive Exons Skipped
- **RI**: Retained Intron
- **MXE**: Mutually Exclusive Exons
- **A5SS**: Alternative 5’ Splice Site
- **A3SS**: Alternative 3’ Splice Site
- **AFE**: Alternative First Exon
- **ALE**: Alternative Last Exon
- **AS**: Alternative Start other than “AFE”
- **AE**: Alternative End other than “ALE”

### Arguments

| Argument           | Function                                                                                     | Required | Example                                                 |
|--------------------|----------------------------------------------------------------------------------------------|----------|---------------------------------------------------------|
| `db_path`          | Caminho para o banco de dados SQLite gerado pelo `get_metadata.py`, contendo metadados das amostras. | Sim      | `/path/to/grasses.db`                                   |
| `sra_id`           | Identificador único da amostra para buscar informações no banco de dados e nomear a saída.   | Sim      | `SRR123456`                                             |
| `bam_file_path`    | Caminho para o arquivo BAM da amostra, gerado após mapeamento com STAR.                      | Sim      | `/path/to/sample.bam`                                   |
| `gff_path`         | Caminho para o arquivo de anotação GFF3 no formato Phytozome do organismo correspondente.    | Sim      | `/path/to/annotation.gff3`                              |
| `output_bed_path`  | Caminho do diretório onde será salvo o arquivo BED de saída contendo os eventos de splicing. | Sim      | `/path/to/output_directory`                             |
| `num_cores`        | Número máximo de núcleos (cores) a serem usados na análise para melhor desempenho.           | Sim      | `4`                                                     |

### Run example

```bash
Rscript SGSeq.R /path/to/grasses.db SRR123456 /path/to/sample.bam /path/to/annotation.gff3 /path/to/output_directory 4

# Alternative Splicing Landscape in Grasses

With the increasing generation of RNAseq data, splicing analyses have become feasible. This process has revealed numerous functions attributed to splicing, including involvement in [leaf morphogenesis](https://doi.org/10.1186/s12870-024-04915-x), [regulation of gene expression](https://doi.org/10.1186/s12864-021-07711-1), and [distinct splicing patterns between animals and plants](https://doi.org/10.1186/s13059-020-02258-y). However, there are still few studies focused on generating splicing data to understand its applications. Therefore, the aim of this project is to generate alternative and constitutive splicing data from RNAseq reads for organisms belonging to the Poaceae family, commonly known as grasses. 

***
## Project overview
👆 Click on project steps bellow to see its details.


```mermaid
flowchart TD
    A(<a href="https://github.com/labbces/SpliceScape/wiki/1.-SRR-metadata-DB-construction">SRR metadata DB construction</a>) --> B(<a href="https://github.com/labbces/SpliceScape/wiki/2.-Filter-SRRs">Filter SRRs</a>)
    B --> C(<a href="https://github.com/labbces/SpliceScape/wiki/3.-Reads-Processing">Reads processing</a>)
    C --> D(<a href="https://github.com/labbces/SpliceScape/wiki/3.-Reads-Processing">Downloading reads</a>)
    D --> E(<a href="https://github.com/labbces/SpliceScape/wiki/3.-Reads-Processing">Cleaning - BBDuK</a>)
    I(<a href="https://github.com/labbces/SpliceScape/wiki/3.4-Splicing-analysis-tools-%E2%80%90-Parser">MAJIQ Parser</a>) <--> H 
    X(<a href="https://github.com/labbces/SpliceScape/wiki/3.2-Reads-Mapping">Genome Generate - STARr</a>) --> M
    E --> M(<a href="https://github.com/labbces/SpliceScape/wiki/3.2-Reads-Mapping">Mapping - STARr</a>)
    M --> F(<a href="https://github.com/labbces/SpliceScape/wiki/3.3-Splicing-Analysis">MAJIQ</a>)
    M --> G(<a href="https://github.com/labbces/SpliceScape/wiki/3.3-Splicing-Analysis">SGSeq</a>)
    F --> H(Merging outputs)
    G --> H
    J(<a href="https://github.com/labbces/SpliceScape/wiki/3.4-Splicing-analysis-tools-%E2%80%90-Parser">SGSeq Parser</a>) <--> H
    H --> K(Final tables) 
    A --> K

    classDef lightBlue fill:#ADD8E6,stroke:#000,stroke-width:1px;
    class C lightBlue;


```
***

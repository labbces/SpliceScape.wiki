# Alternative Splicing Landscape in Grasses

With the increasing generation of RNAseq data, splicing analyses have become feasible. This process has revealed numerous functions attributed to splicing, including involvement in [leaf morphogenesis](https://doi.org/10.1186/s12870-024-04915-x), [regulation of gene expression](https://doi.org/10.1186/s12864-021-07711-1), and [distinct splicing patterns between animals and plants](https://doi.org/10.1186/s13059-020-02258-y). However, there are still few studies focused on generating splicing data to understand its applications. Therefore, the aim of this project is to generate alternative and constitutive splicing data from RNAseq reads for organisms belonging to the Poaceae family, commonly known as grasses. 

***
## Project overview
Click on project steps bellow to see its details.
```mermaid


flowchart TD
    A(<a href="https://github.com/labbces/SplicingLandscapeGrasses/wiki/SRR-metadata-DB-construction">SRR metadata DB construction</a>) --> B(<a href="https://github.com/labbces/SplicingLandscapeGrasses/wiki/Filter-SRRs">Filter SRRs</a>)
    B --> C(<a href="https://github.com/labbces/SplicingLandscapeGrasses/wiki/reads-processing">Reads processing</a>)
    C --> D(Downloading reads)
    D --> E(Mapping)
    I(MAJIQ Parser) <--> H 
    E --> F(<a href="https://github.com/labbces/SplicingLandscapeGrasses/wiki/MAJIQ">MAJIQ</a>)
    E --> G(<a href="https://github.com/labbces/SplicingLandscapeGrasses/wiki/SGSeq">SGSeq</a>)
    F --> H(Merging outputs)
    G --> H
    J(SGSeq Parser) <--> H
    H --> K(Final tables) 
    A --> K

    classDef lightBlue fill:#ADD8E6,stroke:#000,stroke-width:1px;
    class C lightBlue;


```
***

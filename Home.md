# Alternative Splicing Landscape in Grasses

With the increasing generation of RNAseq data, splicing analyses have become feasible. This process has revealed numerous functions attributed to splicing, including involvement in [leaf morphogenesis](https://doi.org/10.1186/s12870-024-04915-x), [regulation of gene expression](https://doi.org/10.1186/s12864-021-07711-1), and [distinct splicing patterns between animals and plants](https://doi.org/10.1186/s13059-020-02258-y). However, there are still few studies focused on generating splicing data to understand its applications. Therefore, the aim of this project is to generate alternative and constitutive splicing data from RNAseq reads for organisms belonging to the Poaceae family, commonly known as grasses. 

***
## Project overview
Click on project steps bellow to see its details.
```mermaid


flowchart TD
    A(<a href="https://github.com/labbces/SplicingLandscapeGrasses/wiki/SRR-metadata-DB-construction">SRR metadata DB construction</a>) --> B(<a href="https://github.com/labbces/SplicingLandscapeGrasses/wiki/Filter-SRRs">Filter SRRs</a>)
    B(<a href="https://github.com/labbces/SplicingLandscapeGrasses/wiki/Filter-SRRs">Filter SRRs</a>) --> C(<a href="https://github.com/labbces/SplicingLandscapeGrasses/wiki/reads-processing">reads processing</a>)
    C(<a href="https://github.com/labbces/SplicingLandscapeGrasses/wiki/reads-processing">reads processing</a>) --> D(<a href="https://github.com/labbces/SplicingLandscapeGrasses/wiki/VAST-Tools">vast-tools</a>)
        C(<a href="https://github.com/labbces/SplicingLandscapeGrasses/wiki/reads-processing">reads processing</a>) --> E(<a href="https://github.com/labbces/SplicingLandscapeGrasses/wiki/SplAdder">SplAdder</a>)





```
***

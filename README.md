# LakeTjornin

## This repo is the documentation following the Environmental DNA Reveals Reykjavík’s Human and Ecological History preprint

**Please cite** 

Environmental DNA Reveals Reykjavík’s Human and Ecological History 

Kurt H. Kjær, Anthony H. Ruter, Mateu Menendez-Serra, Nicola A. Vogel, Abigail D. Ramsøe, Wesley R. Farnsworth, Marie-Louise Siggaard-Andersen, Zihao Huang, Thorfinn S. Korneliussen, Karina K. Sand, Ana Prohaska, Lasse Vinner, Jesper Stenderup, Martin Sikora, Ólafur Ingólfsson, Bjarni F. Einarsson, Egill Erlendsson, Jesper Petersen, Peter C. Ilsøe, Esther R. Guðmundsdóttir, Arni Einarsson, Jón Eríksson, AEGIS Consortium, Frederikke M. Sønderborg, Ladislav Hamerlik, Scott J. Riddell, Orri Vésteinsson, Lars Wörmer, Katherine Richardson, Nicolaj K. Larsen, Ainara Sistiaga, Christoph Dockter, Morten E. Jørgensen, Robbie Waugh, Miriam Schreiber, Joanne R. Russell, Pete E. Hedley, Micha Bayer, Malcolm Macaulay, Sidsel B. Schmidt, Ronja Wonneberger, Yu Guo, Marina P. Marone, Erwang Chen, Axel Himmelbach, Martin Mascher, Nils Stein, Haoran Dong, Yuanyang Cai, Ruairidh Macleod, Lucas P. P. Braga, Chai Hao Chiu, Astrid K. N. Iversen, Michael K. Borregaard, Guðrún Þ. Larsen, Skafti Brynjolfsson, Árni D. Júlíusson, Ralph Fyfe, Laura Scoble, Max Ramsøe, Richard Durbin, Rasmus Nielsen, Yucheng Wang, Mikkel W. Pedersen, Antonio Fernandez-Guerra, David J. Meltzer, Eske Willerslev
bioRxiv 2025.10.08.681091; doi: https://doi.org/10.1101/2025.10.08.681091

We here document the computational and analytical workflows supporting the preprint: from raw sequence data through bioinformatic processing, statistical analyses, visualisations, and interpretation. The analysis consists of several workflows linked below. All linked source snapshots below use full commit IDs.

## Publication preparation

The [reproducibility audit](publication/REPRODUCIBILITY_AUDIT.md) records the source versions inspected on 3 December 2026, missing inputs and dependencies, and the work needed before publication. The [repository manifest](publication/repository-manifest.json) records full commit IDs. All seven downstream analysis snapshots have been confirmed by the corresponding author for the intended publication manuscript. The listed Holi releases are confirmed for main eukaryotic processing and linked to their resolved commits. Microbial processing used a separate workflow whose exact version remains to be recovered; original run records and execution provenance remain to be checked. The audit is a static review, and the workflows have not been rerun as part of this preparation.

## Analysis workflows

Overall the analysis can be split into:
1. Raw read trimming, QC, deduplication, mapping, taxonomic profiling and DNA damage estimation using Holi
    - Main eukaryotic Holi workflow (v0.6.4) [code](https://github.com/GeoGenetics/aeDNA/tree/c8f5c46665c22f46fbc85018922d07c0716eb2d6) with modules [ngs-trim v0.4.4](https://github.com/GeoGenetics/ngs-trim/tree/8153334b46153c03ca7c542b9cd5adcbb7d05ca0), [ngs-derep v0.4.4](https://github.com/GeoGenetics/ngs-derep/tree/c8c815e374841d5097cebf4b824f45cbcad4500e), and [ngs-taxon v0.6.4](https://github.com/GeoGenetics/ngs-taxon/tree/f741bf33250ecf3e6f4573eaf56f45c6bee6c7cd).
    - [Main eukaryotic workflow config](1.Holi/config.yaml).
    - [Microbial workflow config](1.Holi/config_microbial.yaml) belongs to separate processing; its exact workflow repository/commit remains to be identified (see the audit).
2. Taxonomic refinement, DNA Age/Damage models, filtering, and visualization [here](https://github.com/GeoGenetics/Tjornin_Butterfly/tree/a8c9bb11cb6a3214ba0e300258157d66491a9852)
3. Haplogroup determination using phylogenetic placement of animal mitochondrial DNA [here](https://github.com/YCWangLab/Tjornin_mitochondrial_placement/tree/6fa53bb2c20106b2b1912552c9d15fbcaecb6925)
4. Microbial taxonomic profiling, diversity analyses, source-tracking approaches and functional profiling: [here](https://github.com/mateumenendez/tjornin-microbial-analysis/tree/acdcd0b945c2d48fff3c3caa51d3223c29c0ba9f)
5. Metagenomic barcode analysis: [here](https://github.com/nicolaavogel/meta_barcode_analysis/tree/fc9b515c635e932777a79414a2b4f56eef78fa02)
6. Taxonomic overmatching analysis for Rosaceae and Poaceae taxa: [here](https://github.com/nicolaavogel/taxonomic_overmatching/tree/d3ccad5568ea91f09221835947ece556e3d5495e)
7. Barley type analysis [here](https://github.com/abigailramsoe/barley/tree/3de10f0ae2de1976586da1dbb3b513d38e93f14e)
8. Co-occurrence network analysis [here](https://github.com/fantin-mesny/Cooccurrence-network-in-Tj-rnin-sediments/tree/379bc43c0cda511eceacfd72782bdc001ec4eac0)

Lastly, we added individual files of interest from the paper: 
1. The tephra information for Lake Tjornin as an Excel sheet (Tjornen_Tephra_Supp_24.7.25.xlsx)
2. XRF data for Lake Tjornin as an Excel sheet (ISL2022_Tjornen_XRFdata.xlsx)

## Filtered LCA/metaDMG output

The main-analysis table is provided as [datfilt.tsv.gz](supplementary_data_main/datfilt.tsv.gz) (28.6 MB compressed; 49,008 rows). See the [data documentation](supplementary_data_main/README.md) for provenance, checksums and decompression instructions. The original TSV contents are preserved exactly.

## Reference database availability

The reference databases used in these analyses are available on request from the corresponding author.

Mateu Menéndez-Serra’s microbial analysis and its supplied configuration are preserved as provided at the linked versions.

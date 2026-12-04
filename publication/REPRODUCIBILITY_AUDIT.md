# Publication reproducibility audit

Audit date: 3 December 2026. Working branch: `publication-snapshot`. LakeTjornin base commit: `26edf63`.

## Scope and conclusion

All 11 repositories/refs linked from the README were accessible through GitHub. Inspected their commit metadata, complete recursive Git trees (none reported truncation), READMEs and selected workflow/source files at the commits below. This is a static audit, not a successful rerun or verification that the commits generated the manuscript figures. No external analysis was executed, no source archives were assembled, and no release or deposit was published.

At initial inspection, three analysis links used full commit IDs, four used moving branches, and four Holi/module links used tags. On 3 December 2026, the user confirmed all seven downstream analysis snapshots for the intended publication manuscript. All seven README links now use full commit IDs. The user also confirmed the listed Holi/module releases for main eukaryotic processing and separate microbial processing. These releases are now linked by resolved SHA; the exact microbial upstream workflow remains unidentified. Original run logs have not been independently verified. Version confirmation does not establish a successful rerun or resolve the missing inputs and dependencies below.

The machine-readable inventory is [repository-manifest.json](repository-manifest.json). Selected source evidence is retained locally outside Google Drive at `/Users/npl206/LakeTjornin-build/audit-2026-12-03/source-evidence.json`. Permanent evidence links below use the inspected commits, so the audit can be read without that local cache.

## Publication decisions updated 4 December 2026

- Preserve Mateu’s microbial analysis and supplied configuration as provided. The static findings below remain documented limitations, not instructions to modify his analysis. No microbial scripts or configuration have been changed.
- Reference databases are available on request from the corresponding author, as requested by the user. Database deposition is not required by the current preparation scope; version/accession manifests and checksums remain useful for identifying the supplied snapshots.
- The main-analysis filtered LCA/metaDMG table was downloaded from `/projects/caeg/data/pp_analysis/Iceland/main/datfilt.tsv` on 4 December 2026 and added as [datfilt.tsv.gz](../supplementary_data_main/datfilt.tsv.gz). Its SHA-256 matches the server file; lossless decompression reproduces the original bytes. It contains 49,008 rows and compresses from 127,949,723 to 28,602,039 bytes. See the [data documentation](../supplementary_data_main/README.md). Notebook execution and scientific compatibility remain unvalidated; the other missing Butterfly inputs/helpers are not supplied by this table.

## Version inventory

| Repository | Existing reference | Resolved commit | Publication action |
| --- | --- | --- | --- |
| [GeoGenetics/aeDNA](https://github.com/GeoGenetics/aeDNA/tree/c8f5c46665c22f46fbc85018922d07c0716eb2d6) | `c8f5c46665c22f46fbc85018922d07c0716eb2d6` | `c8f5c46665c22f46fbc85018922d07c0716eb2d6` | User-confirmed release for main eukaryotic processing; SHA resolved at audit |
| [GeoGenetics/ngs-trim](https://github.com/GeoGenetics/ngs-trim/tree/8153334b46153c03ca7c542b9cd5adcbb7d05ca0) | `8153334b46153c03ca7c542b9cd5adcbb7d05ca0` | `8153334b46153c03ca7c542b9cd5adcbb7d05ca0` | User-confirmed release for main eukaryotic processing; SHA resolved at audit |
| [GeoGenetics/ngs-derep](https://github.com/GeoGenetics/ngs-derep/tree/c8c815e374841d5097cebf4b824f45cbcad4500e) | `c8c815e374841d5097cebf4b824f45cbcad4500e` | `c8c815e374841d5097cebf4b824f45cbcad4500e` | User-confirmed release for main eukaryotic processing; SHA resolved at audit |
| [GeoGenetics/ngs-taxon](https://github.com/GeoGenetics/ngs-taxon/tree/f741bf33250ecf3e6f4573eaf56f45c6bee6c7cd) | `f741bf33250ecf3e6f4573eaf56f45c6bee6c7cd` | `f741bf33250ecf3e6f4573eaf56f45c6bee6c7cd` | User-confirmed release for main eukaryotic processing; SHA resolved at audit |
| [GeoGenetics/Tjornin_Butterfly](https://github.com/GeoGenetics/Tjornin_Butterfly/tree/a8c9bb11cb6a3214ba0e300258157d66491a9852) | `a8c9bb11cb6a3214ba0e300258157d66491a9852` | `a8c9bb11cb6a3214ba0e300258157d66491a9852` | User-confirmed publication pin, 3 December 2026 |
| [YCWangLab/Tjornin_mitochondrial_placement](https://github.com/YCWangLab/Tjornin_mitochondrial_placement/tree/6fa53bb2c20106b2b1912552c9d15fbcaecb6925) | `6fa53bb2c20106b2b1912552c9d15fbcaecb6925` | `6fa53bb2c20106b2b1912552c9d15fbcaecb6925` | User-confirmed publication pin, 3 December 2026 |
| [mateumenendez/tjornin-microbial-analysis](https://github.com/mateumenendez/tjornin-microbial-analysis/tree/acdcd0b945c2d48fff3c3caa51d3223c29c0ba9f) | `acdcd0b945c2d48fff3c3caa51d3223c29c0ba9f` | `acdcd0b945c2d48fff3c3caa51d3223c29c0ba9f` | User-confirmed publication pin, 3 December 2026 |
| [nicolaavogel/meta_barcode_analysis](https://github.com/nicolaavogel/meta_barcode_analysis/tree/fc9b515c635e932777a79414a2b4f56eef78fa02) | `fc9b515c635e932777a79414a2b4f56eef78fa02` | `fc9b515c635e932777a79414a2b4f56eef78fa02` | User-confirmed publication pin, 3 December 2026 |
| [nicolaavogel/taxonomic_overmatching](https://github.com/nicolaavogel/taxonomic_overmatching/tree/d3ccad5568ea91f09221835947ece556e3d5495e) | `d3ccad5568ea91f09221835947ece556e3d5495e` | `d3ccad5568ea91f09221835947ece556e3d5495e` | User-confirmed publication pin, 3 December 2026 |
| [abigailramsoe/barley](https://github.com/abigailramsoe/barley/tree/3de10f0ae2de1976586da1dbb3b513d38e93f14e) | `3de10f0ae2de1976586da1dbb3b513d38e93f14e` | `3de10f0ae2de1976586da1dbb3b513d38e93f14e` | User-confirmed publication pin, 3 December 2026 |
| [fantin-mesny/Cooccurrence-network-in-Tj-rnin-sediments](https://github.com/fantin-mesny/Cooccurrence-network-in-Tj-rnin-sediments/tree/379bc43c0cda511eceacfd72782bdc001ec4eac0) | `379bc43c0cda511eceacfd72782bdc001ec4eac0` | `379bc43c0cda511eceacfd72782bdc001ec4eac0` | User-confirmed publication pin, 3 December 2026 |

Commit resolution establishes what a tag points to at the audit date, not its historical target at analysis time. Verify against original workflow logs. The user confirmed that the microbial commit dated 2026-09-16 corresponds to the intended publication manuscript. The user also confirmed the network snapshot dated 2026-10-24 for the intended publication manuscript.

## Findings by analysis

### 1. Holi and its three modules — input and execution provenance incomplete

On 3 December 2026 the user confirmed aeDNA v0.6.4, ngs-trim v0.4.4, ngs-derep v0.4.4 and ngs-taxon v0.6.4 for main eukaryotic processing. Microbial processing used a separate workflow/version. Its upstream repository/commit must be recovered independently of the already-confirmed microbial downstream analysis.

The [aeDNA Snakefile](https://github.com/GeoGenetics/aeDNA/blob/c8f5c46665c22f46fbc85018922d07c0716eb2d6/workflow/Snakefile) imports precisely the three tags named by LakeTjornin and sets Snakemake wrappers to `v3.12.1`. Record full SHAs for the modules and wrapper release, and retain the resolved environments. Its [environment.yaml](https://github.com/GeoGenetics/aeDNA/blob/c8f5c46665c22f46fbc85018922d07c0716eb2d6/environment.yaml) leaves Snakemake, its SLURM executor plugin and mamba unversioned.

Both local configs refer to `config/samples.tsv` and `config/units.tsv`, neither supplied in LakeTjornin. Provide publication-safe sample/library/run tables, library type, controls, adapters, FASTQ accessions, checksums and a documented staging layout. Record sample exclusions and merging rules.

Configuration provenance confirmed: on 3 December 2026 the user relayed Mateu’s identification of this file. Mateu Menéndez-Serra added it on 29 October 2025 in [LakeTjornin commit f25f429](https://github.com/GeoGenetics/LakeTjornin/blob/f25f429a80cccbc73b4fb05072260dba6565590d/1.Holi/config_microbial.yaml). The local file is byte-identical to that committed version. This pins the configuration, but the YAML does not specify the executable workflow repository/commit.

The second configuration, [config_microbial.yaml](../1.Holi/config_microbial.yaml), is materially different: extension enabled, vsearch dereplication, duplicate marking, a different reference collection and different filters. It uses `n_shards` / `{n_shard}`, whereas the linked [ngs-taxon schema](https://github.com/GeoGenetics/ngs-taxon/blob/f741bf33250ecf3e6f4573eaf56f45c6bee6c7cd/workflow/schemas/config.schema.yaml) requires `n_chunks` and its [mapping rules](https://github.com/GeoGenetics/ngs-taxon/blob/f741bf33250ecf3e6f4573eaf56f45c6bee6c7cd/workflow/rules/map.smk) use `n_chunk`. The user confirmed separate microbial processing; recover its actual workflow commit/config pairing. The main eukaryotic workflow is not asserted to support this configuration. Preserve the submitted config as evidence; do not rename keys without confirming provenance.

Reference labels (RefSeq August 2022, nt September 2022, custom Norway/polar references and the microbial 20240313 collection) are not complete retrieval instructions. Supply versioned accession manifests, exact FASTA/taxonomy/accession-to-taxid checksums, database construction scripts and index-build versions/commands.

The [metaDMG rules](https://github.com/GeoGenetics/ngs-taxon/blob/f741bf33250ecf3e6f4573eaf56f45c6bee6c7cd/workflow/rules/metadmg.smk) call `/projects/caeg/apps/metaDMG-cpp/metaDMG-cpp` directly and use `--seed $RANDOM`. Recover its exact commit/build and original seeds/logs where available; document numerical tolerance if exact stochastic replay is impossible. The [bam-filter environment](https://github.com/GeoGenetics/ngs-taxon/blob/f741bf33250ecf3e6f4573eaf56f45c6bee6c7cd/workflow/envs/bam_filter.yaml) specifies 1.6.0, while Butterfly describes filterBAM 1.5.1. This may represent different processing stages; document the stage-specific versions rather than assuming equivalence.

### 2. Butterfly — missing custom code and analysis inputs

Version selected: the user approved the 30 October 2025 snapshot on 3 December 2026. October changes affect only the README; the latest notebook changes are from 26 August 2025. Version selection does not resolve the missing inputs/helpers or establish a successful rerun.

The repository includes R Markdown, rendered reports, plots and an `renv.lock` with R 4.4.3 and 116 package entries. That is a useful starting point, but not a self-contained workflow.

[SampleWorkflow.Rmd](https://github.com/GeoGenetics/Tjornin_Butterfly/blob/a8c9bb11cb6a3214ba0e300258157d66491a9852/analysis/SampleWorkflow.Rmd) and [Replicates.Rmd](https://github.com/GeoGenetics/Tjornin_Butterfly/blob/a8c9bb11cb6a3214ba0e300258157d66491a9852/analysis/Replicates.Rmd) source ten server-local helpers absent from the tree: `dmg.R`, `get_calculate_plot_grid.R`, `perk.R`, `damage_est_function.R`, `perk_wrapper.R`, `perk_wrapper_function.R`, `get_dmg_decay_fit.R`, `median.R`, `filter.R`, `getReads.R`.

Archive their exact analysis versions and the remaining absent `supplementary_data_main` inputs (including dates and aggregated statistics); `datfilt.tsv.gz` is now supplied in this repository. Recover the replicate/library mapping and [negative-control inputs](https://github.com/GeoGenetics/Tjornin_Butterfly/blob/a8c9bb11cb6a3214ba0e300258157d66491a9852/analysis/Negatives.Rmd). Replace private rsync/path assumptions in a runnable copy. Document which disabled server chunks must run and which archived intermediates may be used. Verify a clean renv restore and render; HTML output alone is not evidence that source notebooks can reproduce it.

### 3. Mitochondrial placement — parameter templates need completed run records

Version selected: the user approved the 29 October 2025 snapshot on 3 December 2026. Completed run configurations remain outstanding for Zi-Hao Huang/Yucheng Wang. This records a follow-up item only; neither contributor has been contacted, and the workflow has not been rerun.

Four numbered shell workflows, supporting scripts, mitochondrial FASTAs and ultrametric trees are present. The [shell workflows](https://github.com/YCWangLab/Tjornin_mitochondrial_placement/tree/6fa53bb2c20106b2b1912552c9d15fbcaecb6925) contain blank assignments for input paths, parameters and resources. They describe a procedure, but do not encode the completed paper run.

Supply filled, species-specific configs; reference accession/version lists; exact target sample/read lists; VCF and consensus inputs; tool environments (PathPhynder is annotated 1.2.3, but other tools need versions); BEAST seeds, chains, logs, burn-in and convergence criteria; and a figure/result map. Preserve the included reference sequences and trees with checksums.

### 4. Microbial analyses — preserved as supplied; execution limitations documented

Version confirmed: on 3 December 2026, the user confirmed that the existing 16 September 2026 pin corresponds to the microbial results in the intended publication manuscript. Per the user’s 4 December decision, preserve the supplied analysis. The observations below document unvalidated execution and provenance; the analysis has not been rerun.

The pinned tree contains mapping/damage tables, metadata, source-tracking inputs, functional summaries, helper functions and plots. No environment lockfile was found.

The [first R script](https://github.com/mateumenendez/tjornin-microbial-analysis/blob/acdcd0b945c2d48fff3c3caa51d3223c29c0ba9f/scripts/01_taxonomic_integration_and_damage_filtering.R.r) uses `setwd(dir = "")`; it writes species damage data to `results/aggregated/dmg-species-lite.tsv.gz` but later reads `results/dmg-species-lite.tsv.gz`. These path differences are retained as a documented execution limitation; no repair is planned under the current preserve-as-supplied instruction. The README's filenames differ from the actual mixed-case extensions and the SourceTracker shell script.

Document output-directory creation, script order and every intermediate dependency. Pin R/Bioconductor packages and SourceTracker2; preserve source dataset identifiers, database snapshots, parameters and seeds. The [SourceTracker command](https://github.com/mateumenendez/tjornin-microbial-analysis/blob/acdcd0b945c2d48fff3c3caa51d3223c29c0ba9f/scripts/03_sourcetracker_execute.sh) records sampling settings but no explicit seed. Document how [functional profiling](https://github.com/mateumenendez/tjornin-microbial-analysis/blob/acdcd0b945c2d48fff3c3caa51d3223c29c0ba9f/scripts/05_functional_profiling.r) inputs were generated, including reference versions and Anvi'o/KEGG provenance.

### 5. Metagenomic barcode — databases and some results unavailable in the snapshot

Version confirmed: on 3 December 2026, the user confirmed that the existing 28 October 2025 pin corresponds to the barcode results in the intended publication manuscript. The data-deposition, accession and execution-documentation gaps below remain outstanding; the analysis has not been rerun.

The [README](https://github.com/nicolaavogel/meta_barcode_analysis/blob/fc9b515c635e932777a79414a2b4f56eef78fa02/README.md) explicitly states that full databases and full-chloroplast empirical results are supplied on request, and that an ENA identifier will follow. The user has selected on-request availability for reference databases. Full-chloroplast result availability and the ENA placeholder remain separate documentation items; confirm the public accession status independently.

Scripts, simulations, mapping results and plots are present. The tree's tracked blob sizes total approximately 3.72 GB (decimal; not archive size). Use an external data archive rather than copying all outputs into LakeTjornin. Pin rCRUX, gargammel, ART, Bowtie2 and the metaDMG build. Preserve simulation seeds, exact accession versions and database derivation steps. [Empirical mapping](https://github.com/nicolaavogel/meta_barcode_analysis/blob/fc9b515c635e932777a79414a2b4f56eef78fa02/scripts/bar_miner_pip_emp.sh) depends on private paths and a dated local metaDMG executable; [plotting](https://github.com/nicolaavogel/meta_barcode_analysis/blob/fc9b515c635e932777a79414a2b4f56eef78fa02/scripts/plotting.R) uses a local Mac working directory. Reconcile README `script/` references with the actual `scripts/` directory.

### 6. Taxonomic overmatching — pinned code, but plotting dependencies are absent

Version confirmed: on 3 December 2026, the user confirmed the existing 28 October 2025 snapshot for publication. The missing dependencies and provenance documentation below remain outstanding; the analysis has not been rerun.

The pinned tree includes database/accession material, many alignment/result files, scripts and plots (about 2.67 GB in tracked blob sizes).

[plotting.R](https://github.com/nicolaavogel/taxonomic_overmatching/blob/d3ccad5568ea91f09221835947ece556e3d5495e/scripts/plotting.R) sources `mergebamfilterandmetaDMGA.R` from a private Mac directory and reads `../metaData.txt`; neither is present under those names in the inspected tree. It also expects local original/new genus directories. Supply the helper/metadata and map the deposited result layout to script inputs.

[metaDMG_run.sh](https://github.com/nicolaavogel/taxonomic_overmatching/blob/d3ccad5568ea91f09221835947ece556e3d5495e/scripts/metaDMG_run.sh) records seed 1234 and ds library mode, but uses local binary/taxonomy/accession-map paths. Preserve their exact versions and explain library-mode selection. Fix documentation filenames (`map_bowtie2.sh`, `map_bowtie2P.sh`) in a clearly identified revision. Test input/output naming on a small genus/sample subset.

### 7. Barley — source available, but inputs and environment need packaging

Version selected: on 3 December 2026, the user approved the 28 October 2025 snapshot for publication. Reference/input manifests, environment and CEM rebuild instructions remain outstanding; the analysis has not been rerun.

The tree includes CEM C source, Makefile, a compiled executable/object files, metadata lists, scripts and selected results. Rebuild CEM from source in a documented environment rather than relying on the committed binary.

[run_soil.sh](https://github.com/abigailramsoe/barley/blob/3de10f0ae2de1976586da1dbb3b513d38e93f14e/run_soil.sh) and [run_grains.sh](https://github.com/abigailramsoe/barley/blob/3de10f0ae2de1976586da1dbb3b513d38e93f14e/run_grains.sh) discover inputs in private server directories. Supply the exact 78-reference genome manifest with versions/checksums, index-building instructions, soil/grain sample lists, input FASTQ/LCA accessions, downsampling provenance and expected mismatch matrices. Document directory creation, tool/package versions, EM options/convergence and sample-to-figure mapping. Verify a small reproducible CEM example and then the published outputs.

### 8. Co-occurrence network — near-term packaging fixes and missing upstream recipe

Version selected: on 3 December 2026, the user confirmed the 24 October 2026 snapshot for the intended publication manuscript. The execution and provenance gaps below remain outstanding; the analysis has not been rerun.

The tree includes OTU/taxonomy tables, saved modules, classifications, correlation/p-value matrices and figures. [networkAnalysis.py](https://github.com/fantin-mesny/Cooccurrence-network-in-Tj-rnin-sediments/blob/379bc43c0cda511eceacfd72782bdc001ec4eac0/networkAnalysis.py) reads `data/median_correlation.tsv` and `data/pvalues.tsv`, but only `.tsv.gz` versions are tracked. Document decompression or make the reader accept the compressed inputs.

The recomputation branch calls `saveComms('./modules_recomputed.txt')` even though the function requires `comms, outputFile`. The shipped `modules.txt` avoids this branch, but rebuilding modules needs a fix. Louvain/ForceAtlas2 calls have no explicit seed; some null sampling uses iteration-based seeds. Preserve published module assignments and layout coordinates, and document stochastic regeneration separately.

Add a Python environment, the SparCC commands/version/parameters/seeds that generated the supplied matrices, and the OTU-table construction recipe. GTDB r226 metadata is referenced for regenerating ecological classifications but absent from the tree; the derived classifications are present. Distinguish replay using those tables from rebuilding them.

## Cross-cutting publication requirements

1. **Confirm analysis identity.** Authors identify exact commits, manuscript revision, figure/table outputs and any uncommitted changes. Keep observed candidate SHAs separate from approved paper versions.
2. **Preserve code and data separately.** Assemble each approved source snapshot in `/Users/npl206/LakeTjornin-build`, record its original URL, full SHA and retrieval date, retain attribution and license notices, and compute SHA-256 for delivered files. Check submodules and Git LFS payloads explicitly before declaring completeness. A source ZIP is not necessarily a complete dataset or dependency environment.
3. **Clarify licensing.** No LICENSE/COPYING-named files were found in any of the 11 inspected trees. This is a file-inventory finding, not a legal determination. Ask each maintainer to state code/data reuse terms before redistribution. LakeTjornin's GPLv3 file does not establish licensing for independent repositories or datasets. Do not assign licenses on authors' behalf.
4. **Create a data manifest.** Include raw-read accessions, sample/library/control relationships, ages/depths and uncertainty, reference snapshots, intermediate tables, expected outputs, persistent locations, checksums, units and column definitions. Resolve the barcode accession placeholder. For restricted or third-party inputs, record the access route and a runnable permitted example.
5. **Lock execution environments.** Capture tool commits, compiler/runtime versions, OS/architecture, R/Bioconductor/Python lockfiles, Conda explicit specifications or container digests, database build commands, seeds and resource requirements. Record actual paper settings; do not replace them with current defaults.
6. **Map results to the paper.** For every figure/table, name its script/notebook, input files, execution order, output file and expected numerical summary. Record manual edits and GUI steps. Describe supplementary Excel sheets and preserve original workbooks byte-for-byte; add documented tabular exports if useful.
7. **Validate in stages.** First file/checksum verification and configuration validation; then a small clean-environment run; then table/figure regeneration from deposited intermediates; finally a full raw-data rerun where feasible. Record commands, logs, resource use and exact/tolerance-based comparisons. Do not label an unexecuted workflow “verified reproducible”.
8. **Prepare release metadata.** Add author-approved citation metadata, contribution/maintainer contacts, version/changelog, software/data availability wording and an archive inventory. A tag or GitHub link alone is not a permanent archive. The user authorized merging publication preparation into main on 4 December 2026. Publishing a release or depositing on Zenodo still requires explicit approval.

## Prioritized handoff

| Priority | Needed item | Suggested responsible contributor |
| --- | --- | --- |
| Complete (version selection only) | All seven downstream snapshots confirmed by the user for the intended publication manuscript; Holi provenance and reproducibility work remain open | Corresponding author |
| Blocking | Recover Butterfly helper scripts and supplementary input tables | Butterfly analysis lead |
| Blocking | Supply Holi sample/unit manifests, reference checksums, metaDMG build and microbial config/version pairing | Bioinformatics leads |
| High | Retain on-request database availability; clarify full-chloroplast result access and replace ENA placeholder | Barcode analysis lead |
| Blocking | Clarify code/data licensing for linked snapshots | Repository maintainers |
| Preserve as supplied | Retain microbial analysis/configuration unchanged; record execution and provenance limitations | Microbial analysis lead |
| High | Supply overmatching helper/metadata and input layout | Overmatching analysis lead |
| High | Complete mitochondrial and barley run configs/reference manifests | Respective analysis leads |
| High | Resolve network compressed inputs/recomputation call; document SparCC and seeds | Network analysis lead |
| High | Assemble checksummed archives and test representative workflows | Publication repository maintainer |

No contributor has been contacted by this audit. Findings in external repositories are recorded here; their original snapshots have not been edited.

# Main-analysis supplementary data

`datfilt.tsv.gz` contains the filtered LCA/metaDMG table supplied for the main Tjornin analysis. It was retrieved from Dandy on 4 December 2026 and compressed losslessly. No rows, columns, values or filtering settings were changed.

The table contains 49,008 data rows. The [metadata file](datfilt.metadata.json) records the source path, exact sizes, column names and SHA-256 checksums. Fields include taxonomic identifiers/names and lineage, read/alignment summaries, damage-model estimates and confidence intervals, position-specific forward/backward profiles, sample identifiers and classification/fit labels. Column names are preserved exactly; this packaging does not establish a complete scientific data dictionary or validate the original filtering.

## Verify and decompress

Run from this directory:

```sh
shasum -a 256 -c SHA256SUMS
gzip -t datfilt.tsv.gz
gzip -dc datfilt.tsv.gz > datfilt.tsv
shasum -a 256 datfilt.tsv
```

The uncompressed SHA-256 must be:

```text
50c6270c08150bdb92f801f899a75187367d88222b5f60da8e8dcb2cee41fe1d
```

The compressed file is 28,602,039 bytes (27.28 MiB); decompression produces 127,949,723 bytes. Only the gzip file is tracked in Git.

The pinned Butterfly notebooks refer to `../supplementary_data_main/datfilt.tsv`. Decompress and stage this file at that location relative to their analysis directory. Other inputs (including dates and aggregated statistics) and helper scripts are still required; their absence is documented in the [audit](../publication/REPRODUCIBILITY_AUDIT.md). The notebooks have not been rerun with this deposited table.

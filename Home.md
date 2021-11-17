This plugins contains alignment and quality control related [Roddy](https://github.com/TheRoddyWMS/Roddy) workflows:

- PanCancer alignment workflow for 
  - whole genome sequencing (WGS) and
  - whole exome sequencing (WES)
- Whole genome bisulfite workflow (WGBS) using [methylCtools](https://github.com/hovestadt/methylCtools). For tagmentation WGBS and PBAT a modified version is used (described [here](https://doi.org/10.1038/nprot.2013.118)).

These workflows are basically BWA alignment (bwa mem) workflows with plenty of additional quality control steps.

QC-steps acting on the BAM files are mostly done through piping the input data into multiple QC tools simultaneously to minimize I/O and thus maximize throughput. 
 
# Change Logs

Please see the [changelogs file](../blob/master/Changelog.md) for details.
All configuration variables are documented in the XML files in the `resources/configurationFiles/` directory. There is one XML for each workflow. Note that workflows depend on each other, i.e. the WES and WGBS workflows are extension of the WGS workflow -- this can be recognized from the `imports` attribute of the top-level configuration tag in the XMLs. This means that most options of the WGS workflow also affect the other two workflows. Conversely, settings in the WGBS and WES workflow may override those in the WGS workflow. Some processing steps, notably those of the ACEseq quality control (QC) are not valid for the WES workflow. Note that the plugin depends on the [COWorkflowBasePlugin](https://github.com/TheRoddyWMS/COWorkflowsBasePlugin), which has its own configurations affecting this alignment plugin.

See the [Roddy](https://github.com/TheRoddyWMS/Roddy) documentation for general information on how to configure and run workflows.

# BAM and FASTQ Usage

The workflow was originally designed to retrieve the files -- FASTQs and possible BAMs -- from the filesystem by predicting their names using the filename patterns. Usually, the workflow was run on one directory (both input and output directory) and the workflow made sure that all files it expects are present.

It depends on the set of parameters, which BAM file is used as input, e.g. when doing incremental merge.

* If the `bam` parameter is set to some file, an existing target BAM file (derived from the filename pattern in the XML) will be rescued by renaming with a date suffix.
* If `fastq_list` is set (to a semicolon-separated list of files) FASTQ files matching filename patterns are ignored. However, read groups already in the BAM file (no matter whether provided via `bam` or via filename pattern matching) are ignored.
* `bam` and `fastq_list` can be set together. Then all only the explicitly set files are used but other BAM and FASTQ files matching filename patterns are ignored.
* If `useOnlyExistingTargetBam` is set to true, then all existing FASTQ files matching filename patterns are ignored.
* Using `useOnlyExistingTargetBam=true` with 'bam' or 'fastq_list' set is considered a configuration error. The workflow will check this and stop before the job submission.

## Read Group Identifiers

Read group IDs in BAMs are determined (input files) from or stored in (output files) the `ID` attribute in `@RG` header lines. Usually, read group IDs in FASTQ files are determined from filenames using the patterns `${RUN}_${LANE}`. With a metadata input table you can provide FASTQ files with arbitrary file names, because the metadata is taken from the table's columns.

# Running the Workflow

The most important parameters are:

| Parameter  | Example      | Description                            |
|------------|--------------|----------------------------------------|
| INDEX_PREFIX | /path/to/assembly/assembly.fa | The path to the fasta file with the assembled genome(s). Note that the BWA index needs to be this directly and use the string 'assembly.fa' as prefix |
| CHROM_SIZES_FILE | /path/to/assembly/sizes.tsv | A two-column TSV file with chromosome identifiers (1) and number of bases (2). Usually you want the number of bases just be from the set {A, T, C, G}, to ignore all lower-quality bases in the genome in the statistics. | 
| CHR_PREFIX | chrMmu       | With xenograft data used to discern 'matching' and 'nonmatching' identifiers which match the /$CHR_PREFIX$chr$CHR_SUFFIX/ pattern or not, respectively. Also used for WGBS. |
| CHR_SUFFIX | _hsa      | See CHR_PREFIX. |
| CHR_GROUP_NOT_MATCHING | human | See CHR_PREFIX. Default: "nonmatching" |
| CHR_GROUP_MATCHING | mouse | See CHR_PREFIX. Default" "matching" |
| CHROMOSOME_INDICES | "( 1 2 3 )" | Needed for the WGBS workflow to select chromosomes to be processed. This should be a quoted bash array, i.e. with spaces as element separators and including the parentheses. |

A full description of all options in the different workflows can be found in the XML files in `resources/configurationFiles`. Note that workflow configurations inherit from each other in the order "WGS" <- "WES" <- "WGBS". Thus the WGS configuration (analysisQc.xml) contains variables that are overridden by values in the WES configuration (analysisExome.xml), and so forth.

## Xenograft

The WGS and WES workflows can deal with xenograft data simply by aligning against the combined genome. Thus to process xenograft data you need a FASTA file, a genome index, and a matching "chromosome sizes file" -- all with both the host's and xenografted species's genomes. Make sure that the chromosomes from both species have different identifiers, e.g. by pre- or suffixing one of sets of the chromosome names, e.g. with chrMmu or whatever is appropriate.

If you want to have species-specific coverage you additionally need to set some variables. The chromosomes of one of the two species need to be prefixed (`CHR_PREFIX`) and/or suffixed (`CHR_SUFFIX`). For instance you may use a FASTA file with the human chromosomes without (explicitly configured) prefixes, e.g. with chromosomes 1, 2, ..., X, Y, MT and mouse chromosomes prefixed by 'chrMmu'. In this situation use the following configuration values:

* `CHR_PREFIX`=chrMmu
* `CHR_GROUP_MATCHING`=mouse
* `CHR_GROUP_NOT_MATCHING`=human

The result will be that in the files `$sample_$pid(_targetExtract)?.rmdup.bam.DepthOfCoverage(_Target)?_Grouped.txt` two lines are created called "matching" (or "mouse" in the example) and "nonmatching" (or "human in the example). Additionally, these values are collected into the `_qualitycontrol.json` files.

*NOTE:* Currently, the WGBS workflow variant uses the `CHR_PREFIX`-variable for another purpose and, therefore, can not collect dedicated statistics for xenograft data.   

## Information for specific protocols

The plugin contains three related workflows for WGS, WES and WGBS data. The way to invoke a specific workflows is to set the `availableAnalyses` section in the project configuration to the configuration name of the desired workflow (i.e. the name of the configuration file in the plugin's `resources/configurationFiles` directory). Examples will be given below.

## Whole Genome Sequencing (WGS) 

In summary, the WGS workflows first aligns reads per "lane" file, sorts the resulting BAMs. In a second job, the "lane" BAMs are combined and duplication marking is done (no reads are removed). The remaining jobs do some additional QC on the results. In particular, the WGS workfolw does some GC- and replication-timing bias corrections for the coverage estimates, as are described is the documentation of the [ACEseq workflow](https://aceseq.readthedocs.io/en/latest/methods.html#gc-replication-timing-bias-correction).

![WGS job structure](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.github.com/DKFZ-ODCF/AlignmentAndQCWorkflows/master/docs/images/jobs-wgs.puml)

An basic WGS analysis project XML may look like this:

```xml
<configuration
        configurationType="project"
        name="configurationName"
        description="The description">

    <subconfigurations>
        <configuration name="config" usedresourcessize="xl">
            <availableAnalyses>
                <analysis id="WGS" configuration="qcAnalysis"/>
            </availableAnalyses>
        </configuration>
    </subconfigurations>
</configuration>
```

## Whole Exome Sequencing (WES)

For WES data the workflow structure is generally the same as for WGS data, except that the ACEseq QC is not done. The QC statistics for exome data account for the target regions only, otherwise the estimates would be widely off any relevant value.

![WES job structure](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.github.com/DKFZ-ODCF/AlignmentAndQCWorkflows/master/docs/images/jobs-wes.puml)

You can create a target for an WES analysis by referencing the "exomeAnalysis" in the `<availableAnalyses>` block.

```xml
...
                <analysis id="WES" configuration="exomeAnalysis"/>
...
```

## Whole Genome Bisulfite Sequencing (WGBS)

The WGBS variant does bisulfite calling on the fly with a patched version of [methylCtools](https://github.com/hovestadt/methylCtools) that is included in this repository. The workflow can handle not only WGBS but also tagmentation-WGBS data as described by [Wang _et al._, 2013](https://doi.org/10.1038/nprot.2013.118). Tagmentation data is based on independently amplified libraries, which makes it necessary to do independent duplication marking for each individual library before merging everything into a final merged-BAM. Note that this additional merging step only invoked if there are multiple libraries are actually provided.

![WGBS job structure](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.github.com/DKFZ-ODCF/AlignmentAndQCWorkflows/master/docs/images/jobs-wgbs.puml)

The WGBS workflow is invoked if the "bisulfiteCoreAnalysis" configuration is referenced in the `<availableAnalyses>` section of the config file:

```xml
...
                <analysis id="WGBS" configuration="bisulfiteCoreAnalysis"/>
...
```

### Swift Biosciences ACCEL-NGS 1S PLUS & METHYL-SEQ

The protocol produces a second read (R2) fragment-end of on average 8 bp containing non-genomic sequences with low complexity. As these sequences are not of genomic origin they should be trimmed off. Because of read through with fragments shorter than the read length, the advise by Swift Biosciences is to trim off this non-genomic 10 bp from *both* fragment ends (compare [here](https://www.westburg.eu/uploads/fckconnector/6f34a0c2-8c61-4ef2-b79d-fe45db09ba51/2888031684)). Like for the WGS workflow, the trimming off is done by trimmomatic before the actual alignment and can be customized as described by adapting the option `ADAPTOR_TRIMMING_OPTIONS_1`. The variable `ADAPTOR_TRIMMING_OPTIONS_1_SwiftAccelNgs` has the correct trimming parameters for the Swift ACCEL-NGS protocol predefined. You can add the following configuration to your `<configurationvalues>` section:

```xml
<cvalue name="IS_TAGMENTATION" value="false" type="boolean"
        description="true: Ignore 9 bp at read start for methylation statistics"/>
<cvalue name='ADAPTOR_TRIMMING_OPTIONS_1_SwiftAccelNgs' value='"ILLUMINACLIP:${CLIP_INDEX}:2:30:10:8:true SLIDINGWINDOW:4:15 MINLEN:36 HEADCROP:10"' type="string"
        description="Swift Biosciences Accel-NGS Methyl-Seq DNA Library Kit"/>
<cvalue name="ADAPTOR_TRIMMING_OPTIONS_1" value="${ADAPTOR_TRIMMING_OPTIONS_1_SwiftAccelNgs}" type="string"/>
```

Note that here `IS_TAGMENTATION` is set to false, so no additionally ignore 9 bp during bisulphite calling.

Finally note, that we currently use trimmomatic, which -- by itself -- cannot just trim 10 bp from the distal fragment end independent of quality scores. This means that for short fragments only the adapter is trimmed, but not, as suggested by the protocol producer, the additional 10 bp. 

### WGBS-Tagmentation

WGBS-tagmentation ([Wang _et al._, 2013](https://doi.org/10.1038/nprot.2013.118)) produces about 9 bp of genomic sequences on both fragment ends that show a conversion bias. Because these sequences are genomic, they contain information for the alignment and should not get trimmed off completely. However, because they are biased they need to be ignored during the bisulphite calling. This is the function of the patch of [methylCtools](https://github.com/hovestadt/methylCtools), to ignore the biased 9 bp. Therefore, for tagmentation you need to set 

```xml
<cvalue name="IS_TAGMENTATION" value="true"
        description="true: Ignore 9 bp at read start for methylation statistics"/>
``` 

in your configuration.

Note that tagmentation data is based on independently amplified libraries, which makes it necessary to do independent duplication marking for each individual library before merging everything into a final merged-BAM.

### PBAT

The Post-Bisulfite Adapter Tagging (PBAT; [Miura _et al._, 2012](https://doi.org/10.1093/nar/gks454)) protocol produces undirectional read pairs. 

By setting `reorderUndirectionalWGBSReadPairs` the a read-reordering script will be run that decides based on the relative frequencies of TC and AG dinucleotides in both reads, what is the most likely correct orientations of the reads, and may then swap the two reads. Reads that cannot be unambiguously classified are currently dropped. Note that after the swapping, the read-numbers of swapped reads are reversed: What was R1 in the input FASTQ will be R2 in the output BAM, and vice versa. The original script for swapping, including a documentation of the underlying ideas, can be found [here](https://github.com/cimbusch/TWGBS.git).

Furthermore, for PBAT data the "tagmentation" variant of the bisulphite calling should be used, in which the first 9 bp of the reads are ignored. Apparently, there is a conversion bias in the first read bases, probably because of random priming. For more information you can read [this article](https://sequencing.qcfail.com/articles/mispriming-in-pbat-libraries-causes-methylation-bias-and-poor-mapping-efficiencies/). Note that the bias may extend further than 9 bp, but our current script versions can only ignore 9 bases. Feel free to make a pull request, or wait until we are fixing this ourselves. 

```xml
<cvalue name="IS_TAGMENTATION" value="true"
        description="true: Ignore 9 bp at read start for methylation statistics"/>
<cvalue name="reorderUndirectionalWGBSReadPairs" value="true"
        description="true: swap R1/R2 based on nucleotide statistics to approximate directional protocol"/>

```

# Resource Requirements

The workflow is rather tuned to minimize IO. For instance, the tools are glued together using pipes. However, the duplication marking and the BAM sorting steps produce temporary files. These two and the BWA step are also the memory-hungry steps, while BWA is the step that requires most CPU time. 
 
Have a look at the resource definitions in XMLs in the `resources/configurationFiles/` directory, which are rather conservative and will cover almost all 30x-80x human data sets we received from our X10 sequencers. The XMLs contain multiple parameters that allow you can tweak the actually used memory and cores. 

* bwa (BWA_MEM_THREADS)
* mbuffer (MBUFFER_SIZE_LARGE, MBUFFER_SIZE_SMALL)
* sambamba (SAMBAMBA_MARKDUP_OPTS)
* samtools (SAMPESORT_MEMSIZE)
* picard (PICARD_MARKDUP_JVM_OPTS)

Other relevant options are

* The resource requirements depend on the workflow variant that is used (e.g. whether biobambam's bamsort or samtools sort is used to sort the BAM file). Use a fast duplication marker. We found sambamba-0.5.9 to be optimal. Use the `markDuplicatesVariant` variable.
* If you have a large and fast local filesystem thes `useRoddyScratchAsBigFileScratch` to true and set `scratchBaseDirectory` in the `applicationProperties.ini` to a path on that filesystem. This will speed up all temporary file IO.
* Mbuffer is used to buffer short timescale throughput fluctuation and for copying data to multiple output (named) pipes.


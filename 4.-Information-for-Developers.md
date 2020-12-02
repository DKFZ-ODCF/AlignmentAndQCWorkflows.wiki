# Information for Developers

The structure of the different workflow variants included in the plugin has been described in the section [Configuring & Running](2.-Configuring-&-Running). Some of the jobs are rather simple and don't need much documentation, but the `alignAndSortSlim` and `mergeAndMarkDuplicatesSlim` jobs are pretty complex, because they are highly tuned to reduce IO. 

Basically both jobs create -- in a "main-line" -- SAM data as TAM (text-based) and BAM (binary variant) streams and pipe that data into multiple tools for quality control. The quality-control part is identical for the two jobs. Here is the example for the `alignAndSortSlim` job.

![alignAndPairSlim](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.github.com/DKFZ-ODCF/AlignmentAndQCWorkflows/master/docs/images/alignAndSortSlim.puml)

Note that this figure is not complete, which means that parameters and input files may be missing, but it provides a good overview. The implementation of the data-streams is based on pipes and named-pipes/fifos in Bash. Data streams are by `tee` or `mbuffer`, which is not reflected in the figure.
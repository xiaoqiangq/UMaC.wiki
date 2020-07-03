**1. Methylation component**

    java -Xmx4g -jar uMaC-1.0.jar extract -I HCS-1070.dedupped.bam -O HCS-1070.bed 

    usage: java -jar *.jar extract [OPTIONS]

       -I,--input <FILE>                input a bam file (**Required**)

       -O,--output <FILE>               output a bed file (**Required**)

       -Cutoff,--cutoff <int>           cut off the number of reads' CpG sites, default 2

       -Ref,--refMethyRate <FILE>       ref CpG sites' methylation rate, default ./resource/Normal

       -TFx,--tumorRate <double>        initial tumor fraction, default 0.05

       -Tumor,--tumorMethyRate <FILE>   tumor CpG sites' methylation rate, default ./resource/Tumor

       -Window,--window <File>          bins across the whole genome, default ./resource/format.en


bam file is genereted by Bismark mapping the reference genome hg19. And It costs 3-5 hours, when the bam file is 50G.

**2. CNA component**

   Because the CNA component modifies the ichorCNA script, running uMaC is similar to running ichorCNA.
   Here is an example of how to run the R script from the command line:

    Rscript R/uMaC.R --id HCS-1070  --BED HCS-1070.bed  --outDir normalization

    
And Invoking the --help flag will print out the list of options to use. Here, we will briefly describe some of the key arguments to consider.

    Usage: R/uMaC.R [options]
    Options:
	--BED=BED
		Path to tumor BED file. **Required**.

	--id=ID
		Patient ID. Default: [test]

	--normal=NORMAL
		Initial normal contamination; can be more than one value if additional normal initializations are desired. Default: [0.5]

	--ploidy=PLOIDY
		Initial tumour ploidy; can be more than one value if additional ploidy initializations are desired. Default: [c(2,3)]

	--normalPanel=NORMALPANEL
		Median corrected depth from panel of normals. Default: [NULL]

	--altFracThreshold=ALTFRACTHRESHOLD
		Minimum proportion of bins altered required to estimate tumor fraction; if below this threshold, then will be assigned zero tumor fraction. Default: [0.08]

	--chrs=CHRS
		Specify chromosomes to analyze. Default: [c(1:22)]

	--chrTrain=CHRTRAIN
		Specify chromosomes to estimate params. Default: [c(1:22)]

	--coverage=COVERAGE
		PICARD sequencing coverage. Default: [NULL]

	--estimateScPrevalence=ESTIMATESCPREVALENCE
		Estimate subclonal prevalence. Default: [TRUE]

	--lambda=LAMBDA
		Initial Student's t precision; must contain 4 values (e.g. c(1500,1500,1500,1500)); if not provided then will automatically use based on variance of data. Default: [NULL]

	--maxCN=MAXCN
		Total clonal CN states. Default: [3]

	--maxFracCNASubclone=MAXFRACCNASUBCLONE
		Exclude solutions with fraction of subclonal events greater than this value. Default: [0.7]

	--maxFracGenomeSubclone=MAXFRACGENOMESUBCLONE
		Exclude solutions with subclonal genome fraction greater than this value. Default: [0.5]

	--minSegmentBins=MINSEGMENTBINS
		Minimum number of bins for largest segment threshold required to estimate tumor fraction; if below this threshold, then will be assigned zero tumor fraction.

	--plotYLim=PLOTYLIM
		ylim to use for chromosome plots. Default: [c(-2,2)]

	--txnE=TXNE
		Self-transition probability. Increase to decrease number of segments. Default: [0.99999]

	--txnStrength=TXNSTRENGTH
		Transition pseudo-counts. Exponent should be the same as the number of decimal places of --txnE. Default: [10000]

	--outDir=OUTDIR
		Output Directory. Default: [.]

	--includeHOMD=INCLUDEHOMD
		If FALSE, then exclude HOMD state. Useful when using large bins (e.g. 1Mb). Default: [FALSE]

	--genomeBuild=GENOMEBUILD
		Geome build. Default: [hg19]

	--genomeStyle=GENOMESTYLE
		NCBI or UCSC chromosome naming convention; use UCSC if desired output is to have "chr" string. [Default: NCBI]

	--libdir=LIBDIR
		Script library path. Usually exclude this argument unless custom modifications have been made to the uMaC R package code and the user would like to source those R files. Default: [NULL]

	-h, --help
		Show this help message and exit


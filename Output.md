**1. Methylation component**

    java -Xmx4g -jar uMaC-1.0.jar extract -I HCS-1070.dedupped.bam -O HCS-1070.bed 

* Column names in HCS-1070.bed 
  * Chrom
  * Start
  * End
  * ctDNA predicted from Normal persons' cfDNA
  * cfDNA predicted from Normal persons' cfDNA
  * ctDNA Predicted from a tumor patient
  * cfDNA_Predicted from a tumor patient
  * TFx (ctDNA/(ctDNA+cfDNA)) of each bin from a tumor patient


**2. CNA component**

Files output by uMaC.R are similar to ichorCNA's Files output

 **2.1 Files output**

* \<sampleID\>/
   * Directory of plots
* \<sampleID\>/\<sampleID\>.seg
   * Segments called by the Viterbi algorithm. Format is compatible with IGV.
* \<sampleID\>/\<sampleID\>.seg.txt
   * Same as \<sampleID\>.seg but also includes subclonal status of segments (0=clonal, 1=subclonal). Format not compatible with IGV.
* \<sampleID\>/\<sampleID\>.cna.seg
   * Estimated copy number, log ratio, and subclone status for each bin/window.
* \<sampleID\>/\<sampleID\>.params.txt
   * Final converged parameters for optimal solution. Also contains table of converged parameters for all solutions.
* \<sampleID\>/\<sampleID\>.correctedDepth.txt
   * Log2 ratio of each bin/window after correction for GC and mappability biases.
* \<sampleID\>/\<sampleID\>_CNA_chr#.pdf
   * Copy number plot for each individual chromosome.
* \<sampleID\>/\<sampleID\>_bias.pdf
   * Plots illustrating data before/after GC and mappability bias correction.
* \<sampleID\>/\<sampleID\>_correct.pdf
   * Genome wide plot of data before/after GC and mappability bias correction.
* \<sampleID\>/\<sampleID\>_genomeWide_n##-p#.pdf
   * Genome wide plot of data annotated for estimated copy number, tumor fraction, and ploidy for solution initialized with n and p. n=non-tumor proportion; p=tumor ploidy
* \<sampleID\>/\<sampleID\>_genomeWide.pdf
   * Genome wide plot of data annotated for estimated copy number, tumor fraction, and ploidy for the optimal solution.
* \<sampleID\>/\<sampleID\>_tpdf.pdf
   * Plot of students-t distributions for each copy number state using converged parameters from the optimal solution.
* \<sampleID\>/\<sampleID\>.reads.pdf
   * Plot of ctDNA and cfDNA predicted by uMaC.

 **2.2 Important Parameter Definitions in \<sampleID\>_params.txt**

* Tumor Fraction
  * Estimated fraction of enriched ctDNA. Equivalent to purity in bulk tumor analysis.

* GC-Map correction MAD
  * Measure of the noise in the data following GC-content bias correction. Computed as the median absolute deviation of differences between adjacent bins.


 **2.3 Interpreting genome wide plots**

Genome wide plots represent the log2 ratio copy number for each bin (with different length) in the genome. These data points have already been corrected for bias. The color of each data point corresponds to the estimated integer copy number. The color mapping is:

* 1 copy = dark green
* 2 copies = blue
* 3 copies = brown
* 4 copies = red

To get more details for a particular segment, look in the \<sampleID\>.seg or \<sampleID\>.seg.txt file. For specific values for each data point, look in the \<sampleID\>.cna.seg file.
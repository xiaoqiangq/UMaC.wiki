# *uMaC*

**1. Methylation component**

    java -Xmx4g -jar uMaC-1.0.jar extract -I HCS-1070.dedupped.bam -O HCS-1070.bed 

**2. CNA component**

   Because the component modify the ichorCNA, running uMaC is similar to running ichorCNA.
   Here is an example of how to run the R script from the command line:

    Rscript R/MethyCNA.R --id HCS-1070  --BED HCS-1070.bed  --outDir normalization

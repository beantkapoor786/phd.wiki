## Novogene download

```
spack load lftp
lftp usftp21.novogene.com
user X202SC22053189-Z01-F001
```
will prompt for password.
```
set ssl:verify-certificate false
ls
mirror
```

## 1. Fastqc/Multiqc

Data in `/pickett_flora/projects/chestnut_phytophthora/raw_data/novogene_RNA_072022`

Analysis in `/pickett_flora/projects/chestnut_phytophthora/analysis/01_fastqc`

```bash
spack load fastqc
fastqc --threads 60 ../../raw_data/novogene_RNA_072022/01.RawData/*/*gz
```
didn't specify output location, so they landed in raw data dir, move back into analysis dir
```bash
mv ../../raw_data/novogene_RNA_072022/01.RawData/*/*fastqc* .
```
run multiqc
```bash
spack load py-multiqc
multiqc .
```

## 2. Trimming

```bash
for R1 in /pickett_flora/projects/chestnut_phytophthora/raw_data/novogene_RNA_072022/01.RawData/*/*1.fq.gz
do
	R2=`sed 's/1.fq.gz/2.fq.gz/' <(echo $R1)`
	BASE=$( basename $R1 | sed 's/_1.fq.gz//g')
	echo "R1 $R1"
	echo "R2 $R2"
	echo "BASE $BASE"

	echo "/pickett_flora/software/skewer/skewer \
	-x AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGTAGATCTCGGTGGTCGCCGTATCATT \
	-y GATCGGAAGAGCACACGTCTGAACTCCAGTCACGGATGACTATCTCGTATGCCGTCTTCTGCTTG \
	-o $BASE \
	-t 32 \
	-m pe \
	-z \
	$R1 \
	$R2"

	/pickett_flora/software/skewer/skewer \
	-x AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGTAGATCTCGGTGGTCGCCGTATCATT \
	-y GATCGGAAGAGCACACGTCTGAACTCCAGTCACGGATGACTATCTCGTATGCCGTCTTCTGCTTG \
	-o $BASE \
	-t 32 \
	-m pe \
	-z \
	$R1 \
	$R2

done
```
multiqc
```bash
spack load py-multiqc
multiqc .
```

## 3. STAR to Cdent
Run on sphinx instead of flora

Base dir - `/sphinx_local/projects/chestnut_phytophthora/analysis/03_star_Cdent`

Genome at
`/pickett_flora/projects/chestnut_phytophthora/raw_data/phytozome-Cdentata`

### Testing Cdent on sphinx

STAR version=2.7.9a
```bash
/sphinx_local/software/STAR/STAR \
	--runMode genomeGenerate \
	--genomeDir Cdent \
	--genomeSAindexNbases 13 \
	--genomeFastaFiles Cdentata_673_v1.0.fa \
	--runThreadN 20 \
	–sjdbGTFfile Cdentata_673_v1.1.gene_exons.gff3 \
	--sjdbGTFtagExonParentTranscript Parent 
```
Despite trying to include the gff3, star will not recognize it

Test - fails at 20 threads because of ulimit (*OUTPUT FILE* error: could not create output file), seems to work at 10 threads.
```bash
/sphinx_local/software/STAR/STAR \
 --genomeDir ../../raw_data/phytozome-Cdentata/Cdent \
 --readFilesIn ../02_skewer/TZ_9-trimmed-pair1.fastq.gz  ../02_skewer/TZ_9-trimmed-pair2.fastq.gz \
 --readFilesCommand zcat \
 --outFileNamePrefix TZ_9 \
 --outSAMtype BAM SortedByCoordinate \
 --limitBAMsortRAM 107374182400 \
 --runThreadN 10 \
 --outReadsUnmapped Fastx \
 > TZ_9.out &
```
Do them all now

```bash
for R1 in ../02_skewer/*-trimmed-pair1.fastq.gz
do
	R2=`sed 's/pair1/pair2/' <(echo $R1)`
	BASE=$( basename $R1 | sed 's/-trimmed-pair1.fastq.gz//g')
	echo "R1 $R1"
	echo "R2 $R2"
	echo "BASE $BASE"

	echo "/sphinx_local/software/STAR/STAR  \
	--genomeDir ../../raw_data/phytozome-Cdentata/Cdent \
	--readFilesIn $R1 $R2 \
	--readFilesCommand zcat \
	--outFileNamePrefix $BASE \
	--outSAMtype BAM SortedByCoordinate \
        --limitBAMsortRAM 107374182400 \
	--runThreadN 20 \
	--outReadsUnmapped Fastx \
	>& $BASE.star.out"

done
```

multiqc
```bash
spack load py-multiqc
multiqc -n STAR_CdentM_report .
```

now for htsq
```bash
mkdir htseq
cd htseq
spack load py-htseq
ln -s ../../../raw_data/phytozome-Cdentata/Cdentata_673_v1.1.gene_exons.gff3

for F in ../*bam
do

	BASE=$( basename $F | sed 's/Aligned.sortedByCoord.out.bam//g')
	echo "BASE $BASE"

	htseq-count \
	--stranded=no \
	-i "Parent"  \
	-t exon \
	-f bam \
	-r pos \
	--max-reads-in-buffer=100000000 \
	$F \
	Cdentata_673_v1.1.gene_exons.gff3 \
	> $BASE.counts 

done
```

multiqc (lets start giving these better names)
```bash
spack load py-multiqc
multiqc -n HTSeq_CdentM_report .
```


## 4. STAR to Phytophthora cinnamomi

Base dir - `/sphinx_local/projects/chestnut_phytophthora/analysis/04_star_Phyt`

We are going to use the reads that did not map to C. dentata. (I tried all reads but it was taking way too long). 

```bash
for R1 in ../03_star_Cdent/*mate1
do
        R2=`sed 's/mate1/mate2/' <(echo $R1)`
        BASE=$( basename $R1 | sed 's/Unmapped.out.mate1//g')
        echo "R1 $R1"
        echo "R2 $R2"
        echo "BASE $BASE"

        echo "/sphinx_local/software/STAR/STAR \
        --genomeDir ../../raw_data/ncbi-Phyt/Phyt \
        --readFilesIn $R1 $R2 \
        --outFileNamePrefix $BASE \
        --outSAMtype BAM SortedByCoordinate \
        --limitBAMsortRAM 107374182400 \
        --runThreadN 20 \
        >& $BASE.star.out"

        /sphinx_local/software/STAR/STAR \
        --genomeDir ../../raw_data/ncbi-Phyt/Phyt \
        --readFilesIn $R1 $R2 \
        --outFileNamePrefix $BASE \
        --outSAMtype BAM SortedByCoordinate \
        --limitBAMsortRAM 107374182400 \
        --runThreadN 20 \
        >& $BASE.star.out
done
```

Now for htseq
```bash
mkdir htseq
cd htseq
for F in ../*bam
do

	BASE=$( basename $F | sed 's/Aligned.sortedByCoord.out.bam//g')
	echo "BASE $BASE"

	htseq-count \
	--stranded=no \
	-i "Parent"  \
	-t exon \
	-f bam \
	-r pos \
	--max-reads-in-buffer=100000000 \
	$F \
	GCA_018691715.1_ASM1869171v1_genomic.gff \
	> $BASE.counts 

done
```
## 5. STAR to Chinese Chestnut Mahogany Hap 1

Base dir - `/sphinx_local/projects/chestnut_phytophthora/analysis/05_star_Cmoll`

Copied everything to sphinx, ran same as above with same STAR version

**NOTE** - Rest of the analyses is run on Sphinx. Here is the project folder - `/sphinx_local/projects/chestnut_phytophthora`

## 6. DESeq C dentata samples
DESeq was run on control and treated C dentata samples at different timepoints. It is a library available in R but I ran it on Sphinx server just cause it is infinite times faster than my mac.  
Base directory - `/sphinx_local/projects/chestnut_phytophthora/analysis/6_deseq_Cdent`
Commands used - 
```R
# Oct 28

# Read counts have been generated using HTseq. I will use DeSeq2 to figure out differential gene expression between
# control and treated samples across 4 timpepoints.

# soft link gene count files just for C dentata, there should be 48 files in total

# We will use R on server
conda activate R #v4.2.1
R

#############################
# All the codes from now on are run in R instance
#############################

# install DeSeq2 form Bioconductor package, needs to be installed only once
if (!requireNamespace("BiocManager", quietly = TRUE))
  install.packages("BiocManager")

BiocManager::install("DESeq2")

# Load DESeq2 package
library("DESeq2")

# First, we have to make a dataframe in order to tell DeSeq2 about our experimental design
# vector for files names
file_name <- list.files(pattern = "*.txt")

# vector for sample names
sample_name <- gsub(".countsToCdentEllis.txt", "", file_name)

# character vector for conditions
conditions <- c("Control","Control","Control","Control","Control","Control","Treatment","Treatment","Treatment","Treatment","Treatment","Treatment","Control","Control","Control","Control","Control","Control","Treatment","Treatment","Treatment","Treatment","Treatment","Treatment","Control","Control","Control","Control","Control","Control","Treatment","Treatment","Treatment","Treatment","Treatment","Treatment","Control","Control","Control","Control","Control","Control","Treatment","Treatment","Treatment","Treatment","Treatment","Treatment")

# numerical vector for time points
timepoint <- c(3,3,3,3,3,3,3,3,3,3,3,3,6,6,6,6,6,6,6,6,6,6,6,6,12,12,12,12,12,12,12,12,12,12,12,12,24,24,24,24,24,24,24,24,24,24,24,24)

# join all 4 vectors to create a dataframe
sample_table <- data.frame(file_name, sample_name, conditions, timepoint)

# Run a function which creates a DeSeq object using htseq count data
dds <- DESeqDataSetFromHTSeqCount(sampleTable= sample_table, design = ~ conditions + timepoint + conditions:timepoint)

# We got an error saying that time points should be in factors rather than numerical format
timepoint <- as.factor(timepoint)
sample_table <- data.frame(sample_name, file_name, conditions, timepoint)

# Treatment, time and both
dds <- DESeqDataSetFromHTSeqCount(sampleTable= sample_table, design = ~ conditions + timepoint + conditions:timepoint)
dds <- DESeq(dds)

# create PCA plot by first log transforming the data
rld <- rlog(dds, blind = FALSE)
plotPCA(rld, intgroup = c("conditions", "timepoint"))

# only treatment
dds_condition <- DESeqDataSetFromHTSeqCount(sampleTable = sample_table, design = ~conditions)
dds_condition <- DESeq(dds_condition)

# PCA
rld_condition <- rlog(dds_condition, blind = FALSE)
plotPCA(rld, intgroup = "conditions")
```

## 7. DESeq C mollissima samples
Base directory - `/sphinx_local/projects/chestnut_phytophthora/analysis/7_deseq_Cmoll`  
Commands used - 
```R
# Oct 28

# Read counts have been generated using HTseq. I will use DeSeq2 to figure out differential gene expression between
# control and treated samples across 4 timpepoints.

# soft link gene count files just for C mollissima

# We will use R on server
conda activate R #v4.2.1
R

#############################
# All the codes from now on are run in R instance
#############################

# install DeSeq2 form Bioconductor package, needs to be installed only once
if (!requireNamespace("BiocManager", quietly = TRUE))
  install.packages("BiocManager")

BiocManager::install("DESeq2")

# Load DESeq2 package
library("DESeq2")

# First, we have to make a dataframe in order to tell DeSeq2 about our experimental design
# vector for files names
file_name <- list.files(pattern = "*.txt")

# vector for sample names
sample_name <- gsub(".countsToCmollMah1.txt", "", file_name)

# character vector for conditions
conditions <- c("Control","Control","Control","Control","Control","Control","Treatment","Treatment","Treatment","Treatment","Treatment","Treatment","Control","Control","Control","Control","Control","Control","Treatment","Treatment","Treatment","Treatment","Treatment","Treatment","Control","Control","Control","Control","Control","Control","Treatment","Treatment","Treatment","Treatment","Treatment","Treatment","Control","Control","Control","Control","Control","Control","Treatment","Treatment","Treatment","Treatment","Treatment","Treatment")

# numerical vector for time points
timepoint <- c(3,3,3,3,3,3,3,3,3,3,3,3,6,6,6,6,6,6,6,6,6,6,6,6,12,12,12,12,12,12,12,12,12,12,12,12,24,24,24,24,24,24,24,24,24,24,24,24)

# Run a function which creates a DeSeq object using htseq count data
dds <- DESeqDataSetFromHTSeqCount(sampleTable= sample_table, design = ~ conditions + timepoint + conditions:timepoint)

# We got an error saying that time points should be in factors rather than numerical format
timepoint <- as.factor(timepoint)
sample_table <- data.frame(sample_name, file_name, conditions, timepoint)

# Treatment, time and both
dds <- DESeqDataSetFromHTSeqCount(sampleTable= sample_table, design = ~ conditions + timepoint + conditions:timepoint)
dds <- DESeq(dds)

# create PCA plot by first log transforming the data
rld <- rlog(dds, blind = FALSE)
plotPCA(rld, intgroup = c("conditions", "timepoint"))

# only treatment
dds_condition <- DESeqDataSetFromHTSeqCount(sampleTable = sample_table, design = ~conditions)
dds_condition <- DESeq(dds_condition)

# PCA
rld_condition <- rlog(dds_condition, blind = FALSE)
plotPCA(rld, intgroup = "conditions")
```

## 8. DESeq Phytophthora inoculated samples
Base directory - `/sphinx_local/projects/chestnut_phytophthora/analysis/8_deseq_Phyto`  
Commands used - 
```R
# Nov 14, 2022

# Read counts have been generated using HTseq. I will use DeSeq2 to figure out differential gene expression between
# control and treated samples across 4 timpepoints.

# soft link gene count files just for Phytophthora inoculated samples

# We will use R on server
conda activate R #v4.2.1
R

# First, we have to make a dataframe in order to tell DeSeq2 about our experimental design
# vector for files names
file_name <- list.files(pattern = "*.txt")

# vector for sample names
sample_name <- gsub(".countsToPhyt.txt", "", file_name)

# character vector for conditions
conditions <- c("dentata","dentata","dentata","dentata","dentata","dentata","mollissima","mollissima","mollissima","mollissima","mollissima","mollissima","dentata","dentata","dentata","dentata","dentata","dentata","mollissima","mollissima","mollissima","mollissima","mollissima","mollissima","dentata","dentata","dentata","dentata","dentata","dentata","mollissima","mollissima","mollissima","mollissima","mollissima","mollissima","dentata","dentata","dentata","dentata","dentata","dentata","mollissima","mollissima","mollissima","mollissima","mollissima","mollissima")

# numerical vector for time points
timepoint <- c(3,3,3,3,3,3,3,3,3,3,3,3,6,6,6,6,6,6,6,6,6,6,6,6,12,12,12,12,12,12,12,12,12,12,12,12,24,24,24,24,24,24,24,24,24,24,24,24)
timepoint <- as.factor(timepoint)
sample_table <- data.frame(sample_name, file_name, conditions, timepoint)

# Treatment, time and both
dds <- DESeqDataSetFromHTSeqCount(sampleTable= sample_table, design = ~ conditions + timepoint + conditions:timepoint)
dds <- DESeq(dds)

# create PCA plot by first log transforming the data
rld <- rlog(dds, blind = FALSE)
plotPCA(rld, intgroup = c("conditions", "timepoint"))

# only treatment
dds_condition <- DESeqDataSetFromHTSeqCount(sampleTable = sample_table, design = ~conditions)
dds_condition <- DESeq(dds_condition)

# PCA
rld_condition <- rlog(dds_condition, blind = FALSE)
```
[Here](https://drive.google.com/drive/folders/1EdQP8W-Ios11YQhQzJSs7xBpJelFX5q1?usp=share_link) are the PCA plots generated from all the DESeq analyses. There plots were customized using ggplot with [these](https://github.com/statonlab/StatonLabDocs/blob/main/Chestnut%20phytophthora/R%20scripts/deseq_pca_plots.R) commands in R.
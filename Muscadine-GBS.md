* Sphinx directory - `/sphinx_local/projects/muscadineGBS`
* ISAAC directory - `/lustre/isaac/proj/UTK0032/bkapoor/muscadineGBS`
* [Metadata](https://docs.google.com/spreadsheets/d/1idhkbr2Qgp9HfIZMJFl9tHy8KGx8KJdJ/edit?usp=sharing&ouid=105960712942671410972&rtpof=true&sd=true)

***

<details><summary> 1. Demultiplex sequences - Sabre v1.0.0 - Sphinx </summary>
<p>

Base directory - `/sphinx_local/projects/muscadineGBS/analyses/1_demultiplex`

Commands used -
```bash
# there are 3 plates, make separate directory for each plate
mkdir 1_plate 2_plate 3_plate

# soft link raw data to their respective directories
cd 1_plate
ln -s ../../../raw_data/P1_S11_L005_R*gz .

cd ../2_plate/
ln -s ../../../raw_data/P2_S12_L005_R*gz .

cd ../3_plate/
ln -s ../../../raw_data/P3_S13_L005_R*gz .

# create conda env for sabre (just have to do this one time)
conda create -n sabre
conda activate sabre
conda install -c bioconda sabre #v1.0.0

# --------------------
# PLATE 1
# --------------------

# go to 1_plate directory and soft link barcode file
ln -s ../../../raw_data/GBS_barcodes.ApeKI-1-96.txt .

# remove the header line and copy it to a new file
sed "1d" GBS_barcodes.ApeKI-1-96.txt > barcode.txt

# create a new file with plate 1 sample names in it, copied from muscadine DNA samples google sheets
vi 1_plate_sample_names.tsv

# join sample names file and barcode file (make sure they are in order!)
paste barcode.txt 1_plate_sample_names.tsv > barcode_sabre.tsv

# remove the second column
cut -f 1,3 barcode_sabre.tsv > barcode_sample.tsv

# now we need make a copy of the sample name column
awk '{print $1"\t"$2"\t"$2}' barcode_sample.tsv > barcode_sample_pe.txt

# append "_1.fastq" to 2nd column and "_2.fastq" to 3rd column
awk -F'\t' -vOFS='\t' '{ $2=$2"_R1.fastq" }1' barcode_sample_pe.txt | awk -F'\t' -vOFS='\t' '{ $3=$3"_R2.fastq" }1' > barcode_sabre_input.txt

# we have formatted the plate 1 barcode file for sabre!

# NOTE - the final correct formatted barcode file for sabre is 'barcode_sabre_input.txt'. All other similar name files might be confusing but they were needed to generate this file. I need to come up with better names for those files.

# run sabre pe
sabre pe -f P1_S11_L005_R1_001.fastq.gz -r P1_S11_L005_R2_001.fastq.gz -b barcode_sabre_input.txt -u unknown_barcode_plate_1_R1.fastq -w unknown_barcode_plate_1_R2.fastq > out.txt

# gzip all fastq files
gzip *fastq

# --------------------
# PLATE 2
# --------------------

# soft link barcode file
ln -s ../../../raw_data/GBS_barcodes.ApeKI-1-96.txt .

# remove header line and copy to new file
sed "1d" GBS_barcodes.ApeKI-1-96.txt > barcode_1.txt

# create new file with sample names, make sure they are in order
vi plate_2_sample_names.txt

# combine barcode and plate 2 sample names, again they should be in order!
paste barcode_1.txt plate_2_sample_names.txt > barcode_2.txt

# remove 2nd column
cut -f 1,3 barcode_2.txt > barcode_3.txt

# copy sample name column
awk '{print $1"\t"$2"\t"$2}' barcode_3.txt > barcode_4.txt

# append "_1.fastq" to 2nd column and "_2.fastq" to 3rd column
awk -F'\t' -vOFS='\t' '{ $2=$2"_R1.fastq" }1' barcode_4.txt | awk -F'\t' -vOFS='\t' '{ $3=$3"_R2.fastq" }1' > barcode_sabre_input.txt

# WOHOOO - came up with better names for intermediate barcode files

# run sabre
conda activate sabre

sabre pe \
	-f P2_S12_L005_R1_001.fastq.gz \
	-r P2_S12_L005_R2_001.fastq.gz \
	-b barcode_sabre_input.txt \
	-u unknown_barcode_plate_2_R1.fastq \
	-w unknown_barcode_plate_2_R2.fastq \
	> out.txt

# gzip all fastq files
gzip *fastq

# -------------------
# PLATE 3
# -------------------

# soft link barcode file to plate_3 dir
sed "1d" GBS_barcodes.ApeKI-1-96.txt > barcode_1.txt

# make a new file and paste sample names for plate 3
vi plate_3_samples.txt

# combine with barcodes
paste barcode_1.txt plate_3_samples.txt > barcode_2.txt

# remove 2nd column
cut -f 1,3 barcode_2.txt > barcode_3.txt

# copy sample names column
awk '{print $1"\t"$2"\t"$2}' barcode_3.txt > barcode_4.txt

# append "_1.fastq" to 2nd column and "_2.fastq" to 3rd column
awk -F'\t' -vOFS='\t' '{ $2=$2"_R1.fastq" }1' barcode_4.txt | awk -F'\t' -vOFS='\t' '{ $3=$3"_R2.fastq" }1' > barcode_sabre_input.txt

# run sabre
conda activate sabre

sabre pe \
	-f P3_S13_L005_R1_001.fastq.gz \
	-r P3_S13_L005_R2_001.fastq.gz \
	-b barcode_sabre_input.txt \
	-u unknown_barcode_plate_3_R1.fastq \
	-w unknown_barcode_plate_3_R2.fastq \
	> out.txt

# gzip all fastq files
gzip *fastq
```

## -------------------
## Sugargate
## -------------------

One sample was run on both plate2 and plate 3. Rename, then create a combined version
```bash
mv 2_plate/Sugargate_R1.fastq.gz 2_plate/SugargateP2_R1.fastq.gz
mv 2_plate/Sugargate_R2.fastq.gz 2_plate/SugargateP2_R2.fastq.gz
mv 3_plate/Sugargate_R1.fastq.gz 3_plate/SugargateP3_R1.fastq.gz
mv 3_plate/Sugargate_R2.fastq.gz 3_plate/SugargateP3_R2.fastq.gz

zcat *_plate/Sugargate*R1.fastq.gz | pigz > SugargateCombined_R1.fastq.gz
zcat *_plate/Sugargate*R2.fastq.gz | pigz > SugargateCombined_R2.fastq.gz
```

</details>
</p>

***

<details><summary> 2. Quality check - Fastqc and Multiqc - Sphinx </summary>
<p>

Base directory - `/sphinx_local/projects/muscadineGBS/analyses/2_qc`  
The following commands were run for each plate (Plate 1, Plate 2, and Plate 3)
```bash
# soft link fastq files
ln -s ../../1_demultiplex/1_plate/*fastq .

# run fastqc v0.12.1
mkdir fastqc_reports
conda activate fastqc
fastqc -o fastqc_reports/ -t 10 *fastq

# run multiqc v1.12
cd fastqc_reports
conda activate multiqc
multiqc .

# better name
mv multiqc_report.html muscadine_GBS_plate_1_multiqc.html
```

Cleaned up symbolic links tar/gzipped intermediate files.

</details>
</p>

***

<details><summary> 3. Skewer - not used - Sphinx </summary>
<p>

Skewer left PolyGs and adapters, so deleting and using fastp instead. See below.
For each plate:
```
for R1 in /sphinx_local/projects/muscadineGBS/analyses/1_demultiplex/1_plate/*R1.fastq.gz
do
	R2=`sed 's/_R1/_R2/' <(echo $R1)`
	BASE=$( basename $R1 | sed 's/_R1.fastq.gz//g')
	#echo "R1 $R1"
	#echo "R2 $R2"
	echo "BASE $BASE"

	/sphinx_local/software/skewer/skewer \
		-x /sphinx_local/software/Trimmomatic-0.39/adapters/all.fa \
		-t 10 \
		-l 30 \
		$R1 \
		$R2 \
		-o $BASE \
		>& $BASE.trim_output
done
```

gzip output files to save space.

</details>
</p>

***

<details><summary> 3. Fastp - Sphinx </summary>
<p>

For each plate (kept plates separate so i can run 3 jobs in parallel):
```bash
conda activate fastp
for R1 in /sphinx_local/projects/muscadineGBS/analyses/1_demultiplex/1_plate/*R1.fastq.gz
do
	R2=`sed 's/_R1/_R2/' <(echo $R1)`
	BASE=$( basename $R1 | sed 's/_R1.fastq.gz//g')
	#echo "R1 $R1"
	#echo "R2 $R2"
	echo "BASE $BASE"

	fastp \
	--in1 $R1 \
	--out1 $BASE.R1.trimmed.fastq.gz \
	--in2 $R2 \
	--out2 $BASE.R2.trimmed.fastq.gz \
	--dont_eval_duplication \
	--detect_adapter_for_pe \
	--trim_poly_x \
	--length_required=30 \
	--adapter_sequence=AGATCGGAAGAGCACACGTCTGAACTCCAGTCA \
	--adapter_sequence_r2=AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT \
	-h $BASE.html \
	-j $BASE.json

done
```

Also need to grab the Sugargate combined (and I'm deleting the Sugargate P2 and P3 so it doesn't mess up stats downstream, they are still in demultiplexed folder if we need them)
```bash
fastp \
--in1 ../1_demultiplex/SugargateCombined_R1.fastq.gz \
--out1 SugargateCombined.R1.trimmed.fastq.gz \
--in2 ../1_demultiplex/SugargateCombined_R2.fastq.gz \
--out2 SugargateCombined.R2.trimmed.fastq.gz \
--dont_eval_duplication \
--detect_adapter_for_pe \
--trim_poly_x \
--length_required=30 \
--adapter_sequence=AGATCGGAAGAGCACACGTCTGAACTCCAGTCA \
--adapter_sequence_r2=AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT \
-h SugargateCombined.html \
-j SugargateCombined.json
```
</details>
</p>

***

<details><summary> 4. Redo FastQC/MultiQC - Sphinx </summary>
<p>

From the multiQC documentation, it should be able to find fastp reports and summarize, but I couldn't get it to work, so going back to fastqc/multiqc. 
```
# run fastqc v0.12.1
mkdir fastqc_reports
/sphinx_local/software/FastQC/fastqc -o fastqc_reports/ -t 30 ../3_fastp/*fastq

# run multiqc v1.12
cd fastqc_reports
conda activate multiqc
multiqc .

# better name
mv multiqc_report.html muscadine_GBS_postFastp.html
```
I'm tar gzipping the fastqc_reports folder to save room.

</details>
</p>

***

<details><summary> 5. BWA - Sphinx </summary>
<p>
Fastp did a better job of trimming sequences so we are going to align those trimmed sequences to muscadine Carlos genome Huff et al 2023.  

Base directory - `/sphinx_local/projects/muscadineGBS/analyses/5_bwa`. 

Commands used - 
```bash
# download the muscadine reference genome published by Huff et al. 2023
wget https://zenodo.org/records/7944875/files/VITMroCarlos_v1.3_amended.fasta.gz?download=1

# provide better name
mv 'VITMroCarlos_v1.3_amended.fasta.gz?download=1' VITMroCarlos_v1.3_amended.fasta.gz

# unzip
gunzip VITMroCarlos_v1.3_amended.fasta.gz

# index genome for alignment. bwa v.0.7.17 (r1188)
/sphinx_local/software/bwa/bwa index VITMroCarlos_v1.3_amended.fasta

# load samtools so that we can simultaneously covert sam files to sorted bam
spack load /f2klm67 #v1.15.1

# soft link sequences trimmed by fastq as it did a better job of removing adapter sequences
ln -s ../3_fastp/*gz .

# align sequences using bwa
bash align_seqs.sh
```

BWA alignment for loop script -
```bash
for R1 in ./*R1*gz
do
	BASE=`sed 's/.R1.trimmed.fastq.gz//' <(echo $R1)`
	R2=`sed 's/R1/R2/' <(echo $R1)`
	echo $BASE

	/sphinx_local/software/bwa/bwa mem \
		-t 5 \
		./VITMroCarlos_v1.3_amended.fasta \
		$R1 \
		$R2 \
		| samtools sort -@ 5 -o ${BASE}_sorted.bam
done
```
The alignment command is finished. Now it's time to check alignment stats.
```bash
# load samtools
spack load /f2klm67 #v1.15.1

# for loop to calculate alignment stats for each sample
for i in *bam
do
	echo $i
	out=$(basename $i | sed 's/.bam/.stats/')
	samtools flagstat -@ 5 $i > $out
done

# Inspired from Zane's code, put important stats for each sample into one file
for file in *stats
do
        echo $file >> flagstat_summary.tsv &&\
        grep '+ 0 in total' $file | grep -Eo "^[0-9]+" >> flagstat_summary.tsv &&\
        grep '+ 0 mapped' $file | grep -Eo "^[0-9]+" >> flagstat_summary.tsv &&\
        grep '+ 0 primary mapped' $file | grep -Eo "^[0-9]+" >> flagstat_summary.tsv &&\
        grep '+ 0 supplementary' $file  | grep -Eo "^[0-9]+" >> flagstat_summary.tsv
done

# put them in tsv format
awk 'NR % 5 == 1' flagstat_summary.tsv > column1.tsv
awk 'NR % 5 == 2' flagstat_summary.tsv > column2.tsv
awk 'NR % 5 == 3' flagstat_summary.tsv > column3.tsv
awk 'NR % 5 == 4' flagstat_summary.tsv > column4.tsv
awk 'NR % 5 == 0' flagstat_summary.tsv > column5.tsv

paste column1.tsv column2.tsv column3.tsv column4.tsv column5.tsv > final_flagstat_summary.tsv
```
`final_flagstat_summary.tsv` is file which contains important mapping stats in tsv format and it has been copied to muscadine google sheet.

</details>
</p>

***

<details><summary> 6. Picard add read groups - Sphinx </summary>
<p>

Base directory - `/sphinx_local/projects/muscadineGBS/analyses/6_picard`. 
Commands used -
```bash
# soft link sorted bam files
ln -s ../5_bwa/*bam .

# add read groups
for i in *bam
do
	BASE=$(basename $i | sed 's/_sorted.bam//')
	echo "Sample - $BASE"

	java -jar /sphinx_local/software/picard_2.25.5/picard.jar \
		AddOrReplaceReadGroups \
		I=$i \
		O=${BASE}_sorted_RG.bam \
		RGSM=$BASE \
		RGLB=$BASE \
		RGPL=illumina \
		RGPU=$BASE &
done
```

</details>
</p>

***

<details><summary> 7. GATK HaplotypeCaller - ISAAC </summary>
<p>

GATK has a new version available v4.4.0.0, which I have installed here on Sphinx.  
```bash
/sphinx_local/software/gatk-4.4.0.0
```
This GATK version required Java 17 or above so I have installed newest version of Java (JDK 21) here -
```bash
/sphinx_local/software/jdk-21.0.1
```
Now, prepare reference for GATK variant calling -
```bash
/sphinx_local/software/gatk-4.4.0.0/gatk CreateSequenceDictionary -R VITMroCarlos_v1.3_amended.fasta
spack load /f2klm67
samtools faidx VITMroCarlos_v1.3_amended.fasta
```
Call variants -
```bash
for i in *RG.bam
do
	BASE=$(basename $i | sed 's/_sorted_RG.bam//')
	echo $BASE

	/sphinx_local/software/gatk-4.4.0.0/gatk HaplotypeCaller \
		-R VITMroCarlos_v1.3_amended.fasta \
		-I $i \
		-O ${BASE}.g.vcf \
		-ERC GVCF
done
```

Okay, so this for loop went on for 6 days on Sphinx and 109 out of 290 samples were done. It had bottleneck the server so I killed it. Turns out that ISAAC handles this operation better. It creates arrays where tasks are "truly" parallel. So, we will perform the haplotype caller step in ISAAC. I can't believe I am logging into a UT server from India. It's Monday morning here and I am using my neighbor's Wifi cause he graciously allowed me and it's high speed lol. So. first task will be to copy the read group added bam files, muscadine genome files, and their index files from sphinx to ISAAC.

Base directory in ISAAC - `/lustre/isaac/proj/UTK0032/bkapoor/muscadineGBS/analyses/7_gatk`. 

Commands to copy the required files from Sphinx to ISAAC -

```bash
scp *RG* bkapoor@login.isaac.tennessee.edu:/lustre/isaac/proj/UTK0032/bkapoor/muscadineGBS/analyses/7_gatk
scp VITMroCarlos_v1.3_amended.fasta bkapoor@login.isaac.tennessee.edu:/lustre/isaac/proj/UTK0032/bkapoor/muscadineGBS/genome
```

Scp genome file to gatk analysis directory -

```bash
ln -s ../../genome/VITMroCarlos_v1.3_amended.fasta .
```

Create a conda environment for GATK -
```bash
conda create -n gatk
conda activate gatk
conda install -c bioconda gatk4 #v4.0.5.1
```
Ready to submit the job using array -
```bash
sbatch run_haplotype_caller_array.qsh
```
```bash
#!/bin/bash
#SBATCH --job-name=muscadine_haplotype_caller
#SBATCH --nodes=1
#SBATCH --ntasks=2
#SBATCH --mem=25G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --array=0-90
#SBATCH -o %x_%A_%a.out
#SBATCH -e %x_%A_%a.err
#SBATCH --time=8:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=bkapoor@vols.utk.edu

echo "host name : " `hostname`
echo This is array task number $SLURM_ARRAY_TASK_ID

# create an array variable containing the file names
FILES=($(ls -1 *sorted_RG.bam))

# get specific file name, assign it to the array function
        # note that FILE variable is 0-indexed so
        # for convenience we also began the task IDs with 0
ARRAY_FILE=${FILES[$SLURM_ARRAY_TASK_ID]}

# define the BAM file from the array file
BAM=${ARRAY_FILE}

# create an output file name
OUT=$(basename $BAM | sed 's/_sorted_RG.bam//')

echo "BAM: $BAM"
echo "OUT: $OUT"

module load gatk

gatk --java-options "-Xms20G -Xmx20G -XX:+UseParallelGC -XX:ParallelGCThreads=2" \
	HaplotypeCaller \
	-R VITMroCarlos_v1.3_amended.fasta \
	-I $BAM \
	-O ${OUT}_g.vcf \
	--native-pair-hmm-threads 2 \
	--smith-waterman FASTEST_AVAILABLE \
	-ERC GVCF 

echo BAM file $BAM was processed by the GATK Haplotype Caller by Slurm Task ID $SLURM_ARRAY_TASK_ID on $(date)
```
It is running! Wohooooo! I can check the status of the job using this command -
```bash
squeue -u bkapoor
```
*NOTE* - The array queues up to 90 jobs at once that means this script is good enough for 90 samples. We will have to run this again by using these flags one by one -
```bash
#SBATCH --array=91-180
#SBATCH --array=181-270
#SBATCH --array=271-290
```
This job got completed quite nicely. I am done with Haplotype caller for all 290 samples. I realized that there are ways to submit slurm jobs efficiently. When the job is completed, it sends an email which tells us about the % of memory utilized and it was a lower perecentage. That means that out of 25G mem requested, very low mem was being utilized. So, I lowered the requested mem to 15G and it took less time to start.

</details>
</p>

***

<details><summary> 8. GATK GenomicsDBImport - ISAAC </summary>
<p>

Next step is to run GenomicsDBImport. Following some useful information conveyed by Zane, I tried different partition on ISAAC this time. ISAAC has different SLURM quality of service (QOS) categories. Refer to this [page](https://oit.utk.edu/hpsc/isaac-open-enclave-new-kpb/running-jobs-new-cluster-kpb/) for more info. 

Base directory - `/lustre/isaac/proj/UTK0032/bkapoor/muscadineGBS/analyses/8_genotype_vcfs`

Commands used -
```bash
# soft link gvcfs and their index files
ln -s ../7_gatk/*g.vcf* .

# put the names of gvcfs in a text file
ls *g.vcf > gvcfs.list

# soft link genome file
ln -s ../../genome/VITMroCarlos_v1.3_amended.fasta .

# create an intervals file for genome
grep "^>" VITMroCarlos_v1.3_amended.fasta | sed 's/>//' > intervals.list

# submit genomics DB import job
conda activate gatk
sbatch run_genomicsDBimport.qsh
```
Script -
```bash
#!/bin/bash
#SBATCH --job-name=muscadine_DB_import
#SBATCH --nodes=1
#SBATCH --ntasks=2
#SBATCH --mem=192G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=condo-ut-genomics
#SBATCH --qos=genomics
#SBATCH --time=168:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=bkapoor@vols.utk.edu

module load gatk

gatk \
        --java-options "-Xmx180g -Xms180g -XX:ParallelGCThreads=2" \
        GenomicsDBImport \
        --genomicsdb-shared-posixfs-optimizations \
        --reference VITMroCarlos_v1.3_amended.fasta \
        --variant gvcfs.list \
        --genomicsdb-workspace-path muscadine_GBS_DB \
        --overwrite-existing-genomicsdb-workspace \
        --intervals intervals.list \
        --batch-size 50 \
        --merge-contigs-into-num-partitions 25 \
        --reader-threads 2
```
Also, I increased wall time here to `#SBATCH --time=168:00:00` to avoid running into time out issues but it turns out it took way less than that to run -
```bash
Job ID: 1040111
Cluster: isaac
User/Group: bkapoor/tug2106
State: COMPLETED (exit code 0)
Nodes: 1
Cores per node: 6
CPU Utilized: 01:38:25
CPU Efficiency: 16.38% of 10:01:00 core-walltime
Job Wall-clock time: 01:40:10
Memory Utilized: 60.84 GB
Memory Efficiency: 31.69% of 192.00 GB
```

</details>
</p>

***

<details><summary> 9. GATK GenotypeVCFs - Sphinx </summary>
<p>

To avoid running into walltime issues, we will run this step on Sphinx.

Base directory - `/sphinx_local/projects/muscadineGBS/analyses/8_genotype_vcfs`.

Commands used -

```bash
# GenomicsDBImport was run on ISAAC and now the GenotypeVCFs step is run here. Copied the necessary files using scp.
scp -r muscadine_GBS_DB/ bkapoor@sphinx.ag.utk.edu:/sphinx_local/projects/muscadineGBS/analyses/8_genotype_vcfs

# soft link genome
ln -s ../../carlos_genome/VITMroCarlos_v1.3_amended.fasta .

# soft link genome index files
ln -s ../7_gatk/*dict .
ln -s ../7_gatk/*fai .

# run gatk genotypeVCFs
/sphinx_local/software/gatk-4.4.0.0/gatk \
	GenotypeGVCFs \
	-R VITMroCarlos_v1.3_amended.fasta \
       	-V gendb://muscadine_GBS_DB \
	-O muscadine_GBS_vcf.gz

# stats
spack load bcftools #v1.10.2
bcftools stats -f "PASS,." muscadine_GBS.vcf.gz > muscadine_GBS.vcf.stats.txt
```

It finished in 15 hours without any errors.  

SNPs - 1,664,954; Indels - 294,748

</details>
</p>

***

<details><summary> 10. GATK filters - Sphinx </summary>
<p>

Base directory - `/sphinx_local/projects/muscadineGBS/analyses/9_filter_vcf_GATK`. 

Commands used - 
```bash
# soft link genome
ln -s ../../carlos_genome/VITMroCarlos_v1.3_amended.fasta .

# soft link genome index files
ln -s ../7_gatk/*dict .
ln -s ../7_gatk/*fai .

# apply filters advised by GATK
bash gatk_filters.sh

# stats
spack load bcftools #v1.10.2
bcftools stats -f "PASS,." muscadine_GBS_GATK_filtered.vcf.gz > muscadine_GBS_GATK_filtered.vcf.stats.txt
```
```bash
/sphinx_local/software/gatk-4.4.0.0/gatk \
	VariantFiltration \
	-R VITMroCarlos_v1.3_amended.fasta \
	-V muscadine_GBS.vcf.gz \
	-O muscadine_GBS_GATK_filtered.vcf.gz \
	-filter-name "QD_filter" -filter "QD < 2.0" \
	-filter-name "FS_filter" -filter "FS > 60.0" \
	-filter-name "MQ_filter" -filter "MQ < 40.0" \
        -filter-name "SOR_filter" -filter "SOR > 4.0" \
        -filter-name "MQRankSum" -filter "MQRankSum < -12.5" \
        -filter-name "ReadPosRankSum" -filter "ReadPosRankSum < -8.0"
```

SNPs after GATK filters - 1,305,852; Indels after GATK filters - 222,001

</details>
</p>

***

<details><summary> 11. Name change, More filtering, and converted to csv format - Sphinx </summary>
<p>

Before, we move on to more stringent filtering of SNPs with vcftools, let me tell you that it turns out that sample names that we have are wrong. ALL SAMPLE NAMES are wrong. So, Ebraheim wants us to use the Plate number and Position instead of the sample names which is a huuuuggeeeeeee pain in the a**. But it's okay, it's almost holidays and we can do it.

Base directory - `/sphinx_local/projects/muscadineGBS/analyses/10_filter_vcftools`

Okay, so first take the vcf file generated after GATK filters and rename headers -
```bash
# soft link vcf file and index file
ln -s ../9_filter_vcf_GATK/muscadine_GBS_GATK_filtered.vcf.gz* .

# I have the sample names in tsv format, let's change it to a format that bcftools require. First, remove the header line
sed -e "1d" sample_names.tsv > sample_names.txt

# now combine 2 and 3 columns with an underscore between them
sed -i 's/\t/_/2' sample_names.txt

# covert tab to whitespace
sed -i 's/\t/ /g' sample_names.txt

# sample file is ready, use bcftools reader
bcftools reheader -s sample_names.txt muscadine_GBS_GATK_filtered.vcf.gz > muscadine_GBS_corrected.vcf.gz
```
This is how my `sample_names.txt` looks.
```
PAM-1 P1_A1
PAM-2 P1_B1
PAM-3 P1_C1
PAM-4 P1_D1
PAM-5 P1_E1
PAM-6 P1_F1
PAM-7 P1_G1
PAM-8 P1_H1
PAM-9 P1_A2
PAM-10 P1_B2
```
Now, apply Ebraheim's parameters - 
```bash
spack load vcftools
vcftools --gzvcf muscadine_GBS_corrected.vcf.gz --remove-indels --max-missing 0.9 --maf 0.05 --min-alleles 2 --max-alleles 2 --recode --out muscadine_GBS_corrected_max_missing_0.9_maf_0.05

# better name
mv muscadine_GBS_corrected_max_missing_0.9_maf_0.05.recode.vcf muscadine_GBS_corrected_max_missing_0.9_maf_0.05.vcf

# filter variants with PASS parameters
bcftools view -f PASS muscadine_GBS_corrected_max_missing_0.9_maf_0.05.vcf > muscadine_GBS_corrected_max_missing_0.9_maf_0.05_PASS.vcf
```
Then, he wanted us to keep only those sites where SNPs between P2_D11 and P3_10 are identical as they had same sample - SouthernHome. This turned out to be a bigger task than I expected. I am sure there is an easier way to do this. If someone knows about it, then please let me know.
```bash
# find position of both samples
bcftools query -l muscadine_GBS_corrected_max_missing_0.9_maf_0.05_PASS.vcf | grep -n "P2_D11" #252

# IMPORTANT - Since, bcftools uses 0-based index, P2_D11 index is 251

bcftools query -l muscadine_GBS_corrected_max_missing_0.9_maf_0.05_PASS.vcf | grep -n "P3_C10" #169

# IMPORTANT - Since, bcftools uses 0-based index, P3_C10 index is 168

# bcftools filter command so that GTs at P2_D11 and P3_C10 are same, I manually checked and there GTs are identical

# 0/0
bcftools filter -i 'GT[251] == "0/0" && GT[168] == "0/0"' muscadine_GBS_corrected_max_missing_0.9_maf_0.05_PASS.vcf > muscadine_GBS_corrected_max_missing_0.9_maf_0.05_PASS_SouthernHome_1.vcf

# 0/1
bcftools filter -i 'GT[251] == "0/1" && GT[168] == "0/1"' muscadine_GBS_corrected_max_missing_0.9_maf_0.05_PASS.vcf > muscadine_GBS_corrected_max_missing_0.9_maf_0.05_PASS_SouthernHome_2.vcf

# 0|0
bcftools filter -i 'GT[251] == "0|0" && GT[168] == "0|0"' muscadine_GBS_corrected_max_missing_0.9_maf_0.05_PASS.vcf > muscadine_GBS_corrected_max_missing_0.9_maf_0.05_PASS_SouthernHome_3.vcf

# 0|1
bcftools filter -i 'GT[251] == "0|1" && GT[168] == "0|1"' muscadine_GBS_corrected_max_missing_0.9_maf_0.05_PASS.vcf > muscadine_GBS_corrected_max_missing_0.9_maf_0.05_PASS_SouthernHome_4.vcf

# 1/1
bcftools filter -i 'GT[251] == "1/1" && GT[168] == "1/1"' muscadine_GBS_corrected_max_missing_0.9_maf_0.05_PASS.vcf > muscadine_GBS_corrected_max_missing_0.9_maf_0.05_PASS_SouthernHome_5.vcf

# 1|1
bcftools filter -i 'GT[251] == "1|1" && GT[168] == "1|1"' muscadine_GBS_corrected_max_missing_0.9_maf_0.05_PASS.vcf > muscadine_GBS_corrected_max_missing_0.9_maf_0.05_PASS_SouthernHome_6.vcf

# bgzip
conda activate tabix
bgzip *Southern*vcf
tabix *Southern*gz

# concat
bcftools concat -a muscadine_GBS_corrected_max_missing_0.9_maf_0.05_PASS_SouthernHome_1.vcf.gz muscadine_GBS_corrected_max_missing_0.9_maf_0.05_PASS_SouthernHome_2.vcf.gz muscadine_GBS_corrected_max_missing_0.9_maf_0.05_PASS_SouthernHome_3.vcf.gz muscadine_GBS_corrected_max_missing_0.9_maf_0.05_PASS_SouthernHome_4.vcf.gz muscadine_GBS_corrected_max_missing_0.9_maf_0.05_PASS_SouthernHome_5.vcf.gz muscadine_GBS_corrected_max_missing_0.9_maf_0.05_PASS_SouthernHome_6.vcf.gz -o muscadine_GBS_corrected_max_missing_0.9_maf_0.05_PASS_SouthernHome.vcf.gz -O z

# stats
bcftools stats muscadine_GBS_corrected_max_missing_0.9_maf_0.05_PASS_SouthernHome.vcf.gz > muscadine_GBS_corrected_max_missing_0.9_maf_0.05_PASS_SouthernHome.vcf.stats

# convert to csv format
python change_format_vcf.py muscadine_GBS_corrected_max_missing_0.9_maf_0.05_PASS_SouthernHome.vcf muscadine_GBS_corrected_max_missing_0.9_maf_0.05_PASS_SouthernHome.csv

# THIS IS THE FILE THAT EBRAHEIM WANTS, SENT!
```

</details>
</p>

***
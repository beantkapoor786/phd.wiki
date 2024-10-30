## 1. RepeatModeler
RepeatModeler is a de novo transposable element (TE) family identification and modeling package. Output file of this program is used by RepeatMasker to mask the repeat families.
### 1a. Hap A
Base directory - `/pickett_flora/projects/white_oak/version_3/3.3.0/analyses/15_repeat_modeler_hapA`  
Commands used - 
```bash
/pickett_flora/software/RepeatModeler-2.0.2a/BuildDatabase -name q_alba_hapA -engine ncbi q_alba_v3.3.0_hapA.fasta

conda activate perl-devel-size

nohup /pickett_flora/software/RepeatModeler-2.0.2a/RepeatModeler -database q_alba_hapA -pa 10 >& run_1.out &

# Thank God! this run finished successfully, let's change the name of a file to make it more descriptive.

mv consensi.fa.classified q_alba_v3.3.0_hapA_repeat_families.fa.classified
```
### 1b. Hap B
Base directory - `/pickett_flora/projects/white_oak/version_3/3.3.0/analyses/16_repeat_modeler_hapB`  
Commands used - 
```bash
/pickett_flora/software/RepeatModeler-2.0.2a/BuildDatabase -name q_alba_hapB -engine ncbi q_alba_v3.3.0_hapB.fasta

conda activate perl-devel-size

nohup /pickett_flora/software/RepeatModeler-2.0.2a/RepeatModeler -database q_alba_hapB -pa 20 >& run_1.out &

mv consensi.fa.classified q_alba_v3.3.0_hapB_repeat_families.fa.classified
```
## 2. RepeatMasker
RepeatMasker is a program that screens DNA sequences for interspersed repeats and low complexity DNA sequences. We will soft mask our haplotypes which means the repeat families will be lower cased in the genome. Hard mask means repeat families will be masked with Ns.
### 2a. Hap A
Base directory - `/pickett_flora/projects/white_oak/version_3/3.3.0/analyses/17_repeat_masker_hapA`  
Commands used - 
```bash
ln -s ../15_repeat_modeler_hapA/RM_3666420.FriJul231520412021/q_alba_v3.3.0_repeat_families.fa .

ln -s ../../final_files/q_alba_v3.3.0_hapA.fasta .

nohup /pickett_flora/software/RepeatMasker-4.1.2-p1/RepeatMasker \
	-lib q_alba_v3.3.0_hapA_repeat_families.fa.classified \
	-pa 10 \
	-nolow \
	-xsmall \
	-gff q_alba_v3.3.0_hapA.fasta \
	-dir /pickett_flora/projects/white_oak/version_3/3.3.0/analyses/17_repeat_masker_hapA/ &

mv q_alba_v3.3.0_hapA.fasta.masked q_alba_v3.3.0_hapA_soft_masked.fasta

# process repeats
ProcessRepeats -species eudicotyledons q_alba_v3.3.0_hapA.fasta.cat.gz
```
### 2b. Hap B
Base directory - `/pickett_flora/projects/white_oak/version_3/3.3.0/analyses/19_repeat_masker_hapB`  
Commands used - 
```bash
ln -s ../16_repeat_modeler_hapB/RM_1205749.SatJul241726362021/q_alba_v3.3.0_hapB_repeat_families.fa .

ln -s ../../final_files/q_alba_v3.3.0_hapB.fasta .

nohup RepeatMasker -lib q_alba_v3.3.0_hapB_repeat_families.fa \
	-pa 10 \
	-nolow \
	-xsmall \
	-gff q_alba_v3.3.0_hapB.fasta \
	-dir /pickett_flora/projects/white_oak/version_3/3.3.0/analyses/19_repeat_masker_hapB/ &

mv q_alba_v3.3.0_hapB.fasta.masked q_alba_v3.3.0_hapB_soft_masked.fasta

# process repeats
ProcessRepeats -species eudicotyledons q_alba_v3.3.0_hapB.fasta.cat.gz
```
## 3. BRAKER2
BRAKER2 is an extension of BRAKER1 which allows for fully automated training of the gene prediction tools GeneMark-EX and AUGUSTUS from RNA-Seq and/or protein homology information, and that integrates the extrinsic evidence from RNA-Seq and protein homology information into the prediction.  
### Map Tree 46 (MM1) RNA seq to soft masked genome (Hap A)
Base directory - `/pickett_flora/projects/white_oak/version_3/3.3.0/analyses/26_braker_hapA_run1/1_STAR_mapping_RNA_seq`  
### (i) Generate genome index
Commands used - 
```bash
/pickett_flora/software/STAR-2.7.9a/bin/Linux_x86_64/STAR \
	--runMode genomeGenerate \
	--genomeDir . \
	--genomeSAindexNbases 13 \
	--genomeFastaFiles q_alba_v3.3.0_hapA_soft_masked.fasta \
	--runThreadN 20
```
### (ii) Map RNA seq data
Commands used - 
```bash
# soft link round 1 RNA seq data
for i in /pickett_flora/projects/white_oak/raw_data/RNAseq/novogene/samples/w*/*gz; do ln -s $i; done

# soft link round 2 RNA seq data
ln -s /pickett_flora/projects/white_oak/raw_data/RNAseq/novogene/samples/round_2/*gz .

# map rna seq files to the genome using STAR
bash mapping.sh

# merge all separate bam files
spack load samtools@1.9
samtools merge -@ 20 q_alba_v3.3.0_hapA_RNA_seq.bam *bam
```
Scripts used - `mapping.sh`
```bash
for i in ./*fq.gz
do
	samplename=$(basename $i | sed 's/.fq.gz//')
	echo $samplename
	/pickett_flora/software/STAR-2.7.9a/bin/Linux_x86_64/STAR \
	--genomeDir ../1_STAR_index \
	--readFilesIn $i \
	--readFilesCommand gunzip -c \
	--outFileNamePrefix $samplename \
	--outSAMtype BAM SortedByCoordinate \
	--runThreadN 20
done
```
### (iii) Map 454 data to the genome
Base directory - `/pickett_flora/projects/white_oak/version_3/3.3.0/analyses/26_braker_hapA_run1/2_mapping_454_Qalba`  
Commands used - 
```bash
# download 454 white oak RNA reads from NCBI using SRATOOLKIT and accession number
conda activate sratoolkit
fastq-dump SRR006309
fastq-dump SRR006310

# build genome index using gmap
/pickett_flora/software/gmap-2021-07-23/util/gmap_build -D . -d quercus_alba q_alba_v3.3.0_hapA_soft_masked.fasta

# align reads
/pickett_flora/software/gmap-2021-07-23/bin/gmap -D . \
	-d quercus_alba/ \
	-f samse \
	-B 5 \
	-t 20 \
	SRR006309.fastq SRR006310.fastq > q_alba_v3.3.0_soft_masked_454_data.sam
```
### (iv) BRAKER2 run with RNA seq and 454 data merged together
Base directory - `/pickett_flora/projects/white_oak/version_3/3.3.0/analyses/26_braker_hapA_run1/3_braker_annotation_RNA_seq`  
Commands used - 
```bash
# combine the bam files for RNA seq and 454 data
samtools merge -@ 20 q_alba_RNA_and_454_seq.bam *bam

# activate braker env
conda activate braker

# run braker using RNA seq data only
/pickett_flora/software/BRAKER-2.1.6/scripts/braker.pl \
	--genome q_alba_v3.3.0_hapA_soft_masked.fasta \
	--bam q_alba_RNA_and_454_seq.bam \
	--softmasking \
	--cores 20

# number of genes predicted by braker - combination of augustus and genemark annotation
cat braker.gtf | awk '{a[$3]++}END{for(k in a){print k,a[k]}}'

exon 223472
CDS 223472
gene 47055
intron 162995
start_codon 50844
stop_codon 50868
transcript 48593

# provide descriptive names to the output
mv braker.gtf braker_hapA_rna_seq.gtf
mv hintsfile.gff hintsfile_protein.gff
```
### (iv) BRAKER2 run with protein seq data
BRAKER2 manual recommends to run RNA seq data and protein seq data separately and then combine the results of two runs with a program called TSEBRA. Here, we used gene models of red oak and BRAKER2 mode of protein sets of any evolutionary distance.  
Base directory - `/pickett_flora/projects/white_oak/version_3/3.3.0/analyses/26_braker_hapA_run1/4_braker_annotation_Protein_seq`  
Commands used - 
```bash
# load right version of perl
spack load perl@5.32.0

# run prothint script
python /pickett_flora/software/ProtHint-2.6.0/bin/prothint.py --threads 10 q_alba_v3.3.0_hapA_soft_masked.fasta Qrubra_687_v2.1.protein_primaryTranscriptOnly.fa

# activate braker
conda activate braker

# run braker using protein hints - BRAKER mode with proteins of any evolutionary distance
/pickett_flora/software/BRAKER-2.1.6/scripts/braker.pl \
 --genome=q_alba_v3.3.0_hapA_soft_masked.fasta \
 --hints=prothint_augustus.gff \
 --softmasking \
 --cores 10

# provide descriptive names to the output
mv braker.gtf braker_hapA_protein.gtf
mv hintsfile.gff hintsfile_protein.gff
```

### (v) Combine RNA, 454 seq BRAKER run with protein seq BRAKER run
Base directory - `/pickett_flora/projects/white_oak/version_3/3.3.0/analyses/26_braker_hapA_run1/5_combine_braker_RNA_and_protein`  
Commands used - 
```bash
# soft link required files
ln -s ../3_braker_annotation_RNA_seq/braker/braker_hapA_rna_seq.gtf .
ln -s ../3_braker_annotation_RNA_seq/braker/hintsfile_rna.gff .
ln -s ../4_braker_annotation_Protein_seq/braker/braker_hapA_protein.gtf .
ln -s ../4_braker_annotation_Protein_seq/braker/hintsfile_protein.gff .

# fix ids
/pickett_flora/software/TSEBRA/bin/fix_gtf_ids.py --gtf braker_hapA_rna_seq.gtf --out braker_hapA_rna_seq_fixed.gtf
/pickett_flora/software/TSEBRA/bin/fix_gtf_ids.py --gtf braker_hapA_protein.gtf --out braker_hapA_protein_fixed.gtf

# combine braker runs
/pickett_flora/software/TSEBRA/bin/tsebra.py \
	-g braker_hapA_rna_seq_fixed.gtf,braker_hapA_protein_fixed.gtf \
	-c /pickett_flora/software/TSEBRA/config/default.cfg \
	-e hintsfile_rna.gff,hintsfile_protein.gff \
	-o braker_hapA_rna_and_protein_combined.gtf 

# rename the transcripts from TSEBRA output so that gene IDs and transcript IDs are identical
/pickett_flora/software/TSEBRA/bin/rename_gtf.py --gtf braker_hapA_rna_and_protein_combined.gtf --prefix Qalba --translation_tab translation.tab --out braker_hapA_rna_and_protein_combined_renamed.gtf
```
After combining the results, gene prediction numbers are as follows - 
```bash
cat braker_hapA_rna_and_protein_combined_renamed.gtf | awk '{a[$3]++}END{for(k in a){print k,a[k]}}'

exon 169614
CDS 169620
intron 126694
gene 38583
start_codon 42909
stop_codon 42916
transcript 42932
```
So, after BRAKER2 analyses white oak hap A has 38,583 genes!  
And, white oak hap B has 41,077 genes and the analyses folder is here - 
```
/pickett_flora/projects/white_oak/version_3/3.3.0/analyses/27_braker_hapB_run1/5_combine_braker_RNA_and_protein
```

## 4. gFACs
gFACs is a filtering, analysis, and conversion tool to unify genome annotations across alignment and gene prediction frameworks. We will use gFACs to filter the BRAKER2 gene prediction file.
Base directory - `/pickett_flora/projects/white_oak/version_3/3.3.0/analyses/30_gfacs_hapA_run2`  
Commands used - 
```bash
# Sep 07, 2021

# activate env
conda activate gfacs

# run command
perl /pickett_flora/software/gFACs/gFACs.pl \
 -f braker_2.1.5_gtf \
 --statistics \
 --min-CDS-size 300 \
 --min-exon-size 9 \
 --min-intron-size 9 \
 --fasta q_alba_v3.3.0_hapA_soft_masked.fasta \
 --allowed-inframe-stop-codons 0 \
 --unique-genes-only \
 --rem-genes-without-start-and-stop-codon \
 --rem-all-incompletes \
 --get-fasta-without-introns \
 --get-protein-fasta \
 --create-gff3 \
 -p Qalba_hapA \
 -O /pickett_flora/projects/white_oak/version_3/3.3.0/analyses/30_gfacs_hapA_run2/ \
 braker_hapA_rna_and_protein_combined_renamed.gtf

# provide better names
mv Qalba_hapA_genes.fasta q_alba_hapA_v3.3.a1.fasta
mv Qalba_hapA_genes.fasta.faa q_alba_hapA_v3.3.a1.fasta.faa
```
So, after gFACs filtering, we have a total of 31,476 genes!  
And, the Hap B has now 33,271 genes and the analyses folder is here - 
```
/pickett_flora/projects/white_oak/version_3/3.3.0/analyses/34_gfacs_hapB_run1
```

## 5. EnTAP
The Eukaryotic Non-Model Transcriptome Annotation Pipeline (EnTAP) is designed to improve the accuracy, speed, and flexibility of functional gene annotation for de novo assembled transcriptomes in non-model eukaryotes. We will use EnTAP to filter the gFACs output gene prediction file.  
Base directory - `/pickett_flora/projects/white_oak/version_3/3.3.0/analyses/32_entap_hapA_run1`  
Commands used - 
```bash
# load dependencies
spack load diamond
spack load rsem
spack load interproscan
spack load transdecoder

## NOTE - First, go to this directory - "/pickett_flora/software/EnTAP-v0.10.8-beta/" and then run the following command 
# generate config file
/pickett_flora/software/EnTAP-v0.10.8-beta/EnTAP \
 --config \
 -d /pickett_flora/software/EnTAP-v0.10.8-beta/uniprot_sprot.fasta \
 -d /pickett_flora/software/EnTAP-v0.10.8-beta/uniprot_trembl_plants.fasta \
 -d /pickett_flora/software/EnTAP-v0.10.8-beta/eggnog_proteins.fa \
 -d /pickett_flora/software/EnTAP-v0.10.8-beta/refseq_plant.fasta \
 --out-dir /pickett_flora/projects/white_oak/version_3/3.3.0/analyses/32_entap_hapA_run1/

# execute command - thanks Matt for generating the right config file!!!!!
/pickett_flora/software/EnTAP-v0.10.8-beta/EnTAP \
	--runP \
	-t 20 \
	-i q_alba_hapA_v3.3.a1.fasta.faa \
	-d /pickett_flora/software/EnTAP-v0.10.8-beta/bin/uniprot_sprot.dmnd \
	-d /pickett_flora/software/EnTAP-v0.10.8-beta/bin/uniprot_trembl_plants.dmnd \
	--ini /pickett_flora/software/EnTAP-v0.10.8-beta/entap_config_matt.ini
```
After, EnTAP filtering, we are left with 27,563 high confidence genes!  
And, Hap B has 28,645 genes and the analyses folder is here - 
```
/pickett_flora/projects/white_oak/version_3/3.3.0/analyses/37_entap_hapB_run1
```
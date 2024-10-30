## 1. OrthoFinder
I have run orthofinder many times and I have documented the run which has produced accurate species tree.  

Base directory - `/pickett_flora/projects/quercus_rubra/version_2/2.1.0/analyses/59_orthofinder_run2`

Species used -
* _Quercus robur_
* _Quercus rubra_
* _Quercus lobata_
* _Quercus mongolica_
* _Castanea dentata_
* _Castanea mollissima_
* _Cucumis sativus_
* _Prunus persica_
 
Commands used - 
```bash
# Nov 08, 2022

# Run OrthoFinder on more closely related species to Quercus (Castanea, cucumber, and peach)

# download proteomes
# C dentata
curl --cookie jgi_session=/api/sessions/ff866df428b4b4afddd01fe603b25a1e --output download.20221108.110209.zip -d "{\"ids\":{\"Phytozome-673\":[\"605b8465a272c2ee75ae19e5\"]}}" -H "Content-Type: application/json" https://files.jgi.doe.gov/filedownload/

# P persica
cp ../../57_orthofinder/eudicot_proteomes/PhytozomeV13/Ppersica/v2.1/annotation/Ppersica_298_v2.1.protein_primaryTranscriptOnly.fa .

# C mollissima
wget https://download.cncb.ac.cn/gwh/Plants/Castanea_mollissima_Lachesis_assembly.fasta_GWHANWH00000000/GWHANWH00000000.Protein.faa.gz

# C sativus
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/004/075/GCF_000004075.3_Cucumber_9930_V3/GCF_000004075.3_Cucumber_9930_V3_protein.faa.gz

# use python script to extract longest transcripts, if they are the same size, then original file is fine
python pick_longest_transcript.py <file>

# run orthofinder v2.5.4
PATH="$PATH:/pickett_flora/software:/pickett_flora/software/mafft-7.490-with-extensions/bin"
nohup /pickett_flora/software/OrthoFinder-v2.5.4/orthofinder -t 20 -f proteomes/ -M msa &
```

## 3. Downloading raw data to server

```bash
The Illumina, HiC, and pacbio data is available at the links below:

Illumina:
http://www.hagsc.org/restricted_access/redoak/Bark_S2_R1_001.fastq.gz
http://www.hagsc.org/restricted_access/redoak/Bark_S2_R2_001.fastq.gz
http://www.hagsc.org/restricted_access/redoak/Buds_S1_R1_001.fastq.gz
http://www.hagsc.org/restricted_access/redoak/Buds_S1_R2_001.fastq.gz

CLR PACBIO:
http://www.hagsc.org/restricted_access/redoak/m54103_200122_190635.subreads.fastq.gz
http://www.hagsc.org/restricted_access/redoak/m54103_200124_173411.subreads.fastq.gz
http://www.hagsc.org/restricted_access/redoak/m54103_200125_134714.subreads.fastq.gz
http://www.hagsc.org/restricted_access/redoak/m54103_200126_100051.subreads.fastq.gz
http://www.hagsc.org/restricted_access/redoak/m54103_200128_182727.subreads.fastq.gz
http://www.hagsc.org/restricted_access/redoak/m54103_200129_144051.subreads.fastq.gz

HIC:
http://www.hagsc.org/restricted_access/redoak/JBMS_HiC_CGATGT_Red_Oak_HiC_I1018_L2_R1.fastq.bz2
http://www.hagsc.org/restricted_access/redoak/JBMS_HiC_CGATGT_Red_Oak_HiC_I1018_L2_R2.fastq.bz2

username: redoak
password: R1e2d34*o7a8K9

Try downloading the Illumina data from this address:

Here’s the FTP Site information…

FTP: transfer.hagsc.org. (Use FTP with TLS/SSL)
User: mahogany
Pass: *I@NHXuq
```
Commands used:
```bash
wget -r --user=redoak --password='R1e2d34*o7a8K9' http://www.hagsc.org/restricted_access/redoak/m54103_200122_190635.subreads.fastq.gz
```
As of now, couldn't download the Illumina data.

## 4. Comparing red oak and American chestnut genome (protein sequences)
Base directory - `/pickett_flora/projects/quercus_rubra/version_2/2.1.0/analyses/3_proteins_redoak_vs_american_chestnut`  

Commands used - 
```bash
# generate database
makeblastdb -in Qrubra_687_v2.1.protein.fa -dbtype prot

# blast red oak protein file to american chestnut protein file
nohup blastp -query Cdentata_673_v1.1.protein.fa -db Qrubra_687_v2.1.protein.fa -out Qrubra_vs_Cdentata_protein_blast_results -outfmt 6 -num_threads 20 &

# filter for unique best hit
python filter_BLAST_for_uniq_hits.py Qrubra_vs_Cdentata_protein_blast_results 

# create karyotype file for q rubra
python karyotype_q_rubra.py

# this will create karyotype file for 966 scaffolds which are not possible to display on circos, therefore we will extract just
# the 12 big pseudochromosomes from the karyotype file
head -12 karyotype_q_rubra.txt > karyotype_q_rubra_chromosomes.txt

# create karyotype file for C dentata
python karyotype_c_dentata.py
head -12 karyotype_c_dentata.txt > karyotype_c_dentata_chromosomes.txt

# Since we did blast for protein-protein file for red oak and american chestnut, we used gff files of red oak and chestnut to create
# links file. It took me almost 1.5 days to generate python code for this!
python links_protein_2.py

spack load circos
circos -conf <conf_file>
```

R code for linear comparison plots are available [here](https://drive.google.com/drive/folders/1SHgH3eZSpVQpTFbT4VTRs9kqMsJtHyGh?usp=sharing).

## 5. Mapping illumina reads to the genome and calling SNPs
Base directory - `/pickett_flora/projects/quercus_rubra/version_2/2.1.0/analyses/5_map_illumina_reads_to_genome`

### (a) Mapping illumina reads using bwa
Directory - `/pickett_flora/projects/quercus_rubra/version_2/2.1.0/analyses/5_map_illumina_reads_to_genome/1_bwa`  

Scripts used with the codes - 
* `convert_to_sorted_bam.sh`
```bash
for i in *sam
do
	sample=$(echo $i | sed 's/.sam//')
	samtools sort -@ 10 -o ${sample}.sorted.bam -O bam $i
done
```

Commands used - 
```bash
# soft link red oak genome
ln -s ../../../../quercus_rubra_genome/q_rubra_v2.1/assembly/Qrubra_687_v2.0.fa .

# soft link illumina reads
ln -s ../../../../raw_data/illumina/*gz .

# load bwa
spack load bwa

# index genome
bwa index Qrubra_687_v2.0.fa

# align buds reads
bwa mem -t 20 Qrubra_687_v2.0.fa Buds_S1_R1_001.fastq.gz Buds_S1_R2_001.fastq.gz > Buds_aln.sam
# the above command finished with the message at the end - buffer error

# align bark reads
nohup bwa mem -t 20 Qrubra_687_v2.0.fa Bark_S2_R1_001.fastq.gz Bark_S2_R2_001.fastq.gz > Bark_aln.sam &

# align undetermined samples
bwa mem -t 40 Qrubra_687_v2.0.fa Undetermined_S0_R1_001.fastq.gz Undetermined_S0_R2_001.fastq.gz > undetermined_aln.sam

# sort sam file
bash convert_to_sorted_bam.sh
```

### (b) Calling SNPs using FreeBayes
Directory - `/pickett_flora/projects/quercus_rubra/version_2/2.1.0/analyses/5_map_illumina_reads_to_genome/2_freebayes`  

Scripts used with the codes - 
* `sambamba.sh`
```bash
for i in *sorted.bam
do
	sample=$(echo $i | sed 's/_sorted.bam//')
	/pickett_flora/software/sambamba-0.8.0-linux-amd64-static markdup $i ${sample}.sorted.dedup.bam
done
```

* `variant_calling.sh`
```bash
for i in *.dedup.bam
do
	sample=$(echo $i | sed 's/_sorted.bam//')
	freebayes -f Qrubra_687_v2.0.fa $i > ${sample}.vcf
done
```

Commands used - 
```bash
ln -s ../../../../../quercus_rubra_genome/q_rubra_v2.1/assembly/Qrubra_687_v2.0.fa .

ln -s ../1_bwa/*bam .

conda install -c bioconda freebayes 

# remove duplicates using sambamba
bash sambamba.sh

# run freebayes
bash variant_calling.sh
```

## 6. Mapping PacBio long reads to the genome and calling structural variants (SVs)
Base directory - `/pickett_flora/projects/quercus_rubra/version_2/2.1.0/analyses/6_map_pacbio_reads_to_genome`  

### (a) Mapping PacBio long reads
Directory - `/pickett_flora/projects/quercus_rubra/version_2/2.1.0/analyses/6_map_pacbio_reads_to_genome/1_mapping_files`  
Scripts used -
* `nglmr_mapping.sh`
```bash
for i in *gz
do
	sample=$(echo $i | sed 's/.subreads.fastq.gz//')
	/pickett_flora/software/ngmlr-0.2.8-dev/ngmlr \
	-t 20 \
	-r Qrubra_687_v2.0.fa \
	-q $i \
	-o ${sample}.bam \
	--bam-fix \
	>& ${sample}.output &
done
```

* `sort_bam.sh`
```bash
for i in *bam
do
	sample=$(echo $i | sed 's/.bam//')
	samtools sort -@ 20 $i -o ${sample}.sorted.bam
done
```

Commands used - 
```bash
# load the right version of samtools
spack load samtools@1.9

bash nglmr_mapping.sh

# this command created bam and sam files, we can quickly check the integrity of bam files
samtools quickcheck *.bam && echo 'all ok' || echo 'fail!'

# sort bam files
bash sort_bam.sh
```

### (b) Calling SVs
Directory - `/pickett_flora/projects/quercus_rubra/version_2/2.1.0/analyses/6_map_pacbio_reads_to_genome/2_sniffles`
Scripts used - 
* `sv_script.sh`
```bash
for i in *sorted*
do
	sample=$(echo $i | sed 's/.sorted.bam//')
	/pickett_flora/software/Sniffles-1.0.12a/bin/sniffles-core-1.0.12/sniffles \
	-m $i \
	-v ${sample}.vcf \
	-t 40 \
	>& ${sample}.out &
done
```

Commands used - 
```bash
bash sv_script.sh
```

## 7. Comparing red oak and california oak genome (protein sequence files)

**NOTE** - This directory has been removed as it wasn't included in the final manuscript however the commands documented should work for a similar analysis.  

Base directory - `/pickett_flora/projects/quercus_rubra/version_2/2.1.0/analyses/7_proteins_redoak_vs_california_oak`  
Commands used - 
```bash
# download protein file for valley oak/california oak
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/001/633/185/GCF_001633185.1_ValleyOak3.0/GCF_001633185.1_ValleyOak3.0_protein.faa.gz
gunzip GCF_001633185.1_ValleyOak3.0_protein.faa.gz

# download gene annotation file for california oak
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/001/633/185/GCF_001633185.1_ValleyOak3.0/GCF_001633185.1_ValleyOak3.0_genomic.gff.gz
gunzip GCF_001633185.1_ValleyOak3.0_genomic.gff.gz

# create database and run blastp
makeblastdb -in Qrubra_687_v2.1.protein.fa -dbtype prot
nohup blastp -query GCF_001633185.1_ValleyOak3.0_protein.faa -db Qrubra_687_v2.1.protein.fa -out Qrubra_vs_Qlobata_proteins_blast_results -outfmt 6 &

# filter unique hits
python filter_BLAST_for_uniq_hits.py Qrubra_vs_Qlobata_proteins_blast_results 

# soft link q rubra genome we need this for karyotype
ln -s ../../../../quercus_rubra_genome/q_rubra_v2.1/assembly/Qrubra_687_v2.0.fa .
python karyotype_q_rubra.py
head -12 karyotype_q_rubra.txt > karyotype_q_rubra_12_chr.txt

# download lobata genome for karyotype
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/001/633/185/GCF_001633185.1_ValleyOak3.0/GCF_001633185.1_ValleyOak3.0_genomic.fna.gz
python karyotype_q_lobata.py

# copy the gene annotation file we need this for links file
cp ../../../../quercus_rubra_genome/q_rubra_v2.1/annotation/Qrubra_687_v2.1.gene.gff3 .

# modify code for links file and run command
python links.txt

spack load circos
circos -conf <conf_file>
```
R code for linear plots are available [here](https://drive.google.com/drive/folders/1UjE_LvaPnAcPfICUi2VgLJnx5_ynIGqs?usp=sharing).

## 8. Comparing red oak and pedunculate oak genomes (protein sequences)

**NOTE** - This directory has been removed as it wasn't included in the final manuscript however the commands documented should work for a similar analysis.  

Base directory - `/pickett_flora/projects/quercus_rubra/version_2/2.1.0/analyses/8_proteins_rubra_vs_robur`
Commands used - 
```bash
# download robur files
wget https://urgi.versailles.inra.fr/download/oak/Qrob_PM1N.fa.gz
wget https://urgi.versailles.inra.fr/download/oak/Qrob_PM1N_CDS_aa_20161004.fa.gz
wget https://urgi.versailles.inra.fr/download/oak/Qrob_PM1N_genes_20161004.gff.gz

# soft link rubra files
ln -s ../../../../quercus_rubra_genome/q_rubra_v2.1/annotation/Qrubra_687_v2.1.gene.gff3 .
ln -s ../../../../quercus_rubra_genome/q_rubra_v2.1/annotation/Qrubra_687_v2.1.protein.fa .

# create database and run blastp
makeblastdb -in Qrubra_687_v2.1.protein.fa -dbtype prot
nohup blastp -query Qrob_PM1N_CDS_aa_20161004.fa -db Qrubra_687_v2.1.protein.fa -out rubra_vs_robur_protein_blast_results -outfmt 6 -num_threads 20 &

# filter for unique hits
python filter_BLAST_for_uniq_hits.py rubra_vs_robur_protein_blast_results

# rubra karyotype files
python karyotype_q_rubra.py
head -12 karyotype_q_rubra.txt > karyotype_q_rubra_chromosomes.txt

# robur karyotype files
python karyotype_q_robur.py
head -12 karyotype_q_robur.txt > karyotype_q_rubor_chromosomes.txt

# modify code for links file and run command
python links.txt

spack load circos
circos -conf <conf_file>
```
R codes for linear comparison plots are available [here](https://drive.google.com/drive/folders/1VudGRUN0U7FBiu1hYg2q5Ucsr22OsvBw?usp=sharing).

## 9. Red oak parental genomes
Documentation for red oak parental genomes is available here - https://github.com/statonlab/StatonLabDocs/wiki/Red-oak-parental-genome-versioning

## 10. SyRI comparison
Base directory - `/pickett_flora/projects/quercus_rubra/analyses_parents/12_sm1_vs_ref_syri`  
Commands used - 
```bash
# extract out chromosomes
python extract_seqs.py q_rubra_SM1_v1.2.0.fasta sm1_chrs.txt sm1_chrs.fasta unmapped.fasta
python extract_seqs.py Qrubra_687_v2.0.fa ref.txt ref_chrs.fasta unmapped.fasta

# align genomes
conda activate minimap2
minimap2 -ax asm5 --eqx -t 40 ref_chrs.fasta sm1_chrs.fasta > ref_sm1.sam

# sam to bam
conda activate samtools
samtools view -b -@ 40 ref_sm1.sam > ref_sm1.bam

# run syri
conda activate syri
python /pickett_flora/software/syri-1.5/syri/bin/syri -c ref_sm1.bam -r ref_chrs.fasta -q sm1_chrs.fasta -F B --cigar --nc 40
python /pickett_flora/software/syri-1.5/syri/bin/plotsr syri.out ref_chrs.fasta sm1_chrs.fasta -H 8 -W 5
```

## 11. Sniffles variant calling
Base directory - `/pickett_flora/projects/quercus_rubra/analyses_parents/6_sniffles_and_SURVIVOR`  
Nanopore and PacBio reads are already mapped to the reference genome. I used sniffles here to call the SVs individually and then merged the vcf file with SURVIVOR.  

Commands used - 
```bash
# call SVs in parental genomes and reference genome like this
conda activate sniffles
sniffles --input SM1_ngmlr_sorted_read_groups_marked_dups.bam --vcf SM1_sniffles.vcf --threads 10 --reference Qrubra_687_v2.0.fa
 
# sort vcf files
conda activate vcflib

# individual sorting command
vcfsort ref_sniffles.vcf > ref_sniffles_sorted.vcf

# collect sorted files names in a text file
ls *sorted* > sample_files

# merge vcfs - this command just merges the vcf file without doing anything else to them
/pickett_flora/software/SURVIVOR/Debug/SURVIVOR merge sample_files 1000 1 1 1 0 30 red_oak_pedigree_sniffles_merged.vcf

# extract the overlap information
perl -ne 'print "$1\n" if /SUPP_VEC=([^,;]+)/' red_oak_pedigree_survivor.vcf | sed -e 's/\(.\)/\1 /g' > sample_merged_overlap.txt

# sort vcf file and create index
conda activate vcflib
vcfsort red_oak_pedigree_survivor.vcf >  red_oak_pedigree_survivor_sorted.vcf
conda deactivate

conda activate tabix
bgzip red_oak_pedigree_survivor.vcf
tabix red_oak_pedigree_survivor.vcf.gz

# go to R studio for further analyses
# used codes from here - https://github.com/fritzsedlazeck/SURVIVOR/wiki#plotting-the-comparison-of-multiple-input-vcf-files-after-merging
```

**IMPORTANT NOTE** - I tried this protocol but this has been deprecated as I write (03-29-2021). There is another multi-sample variant calling protocol which does not use SURVIVOR and we used that instead. The results from this analyses have been removed.

## 12. CAFE5 - with new quercus genomes

**NOTE** - This directory has been removed as it wasn't included in the final manuscript however the commands documented should work for a similar analysis.  

I ran CAFE5 again with new released quercus genomes.  
Base directory - `/pickett_flora/projects/quercus_rubra/version_2/2.1.0/analyses/58_cafe5`  
Commands used - 
```bash
# Nov 01

# Let's start this from scratch. Copy the gene count file for each orthogroup and rooted species tree from orthofinder directory
# to this one. We will need to make manual edits to gene count file

# first delete the last column
awk '{$12=""; print $0}' Orthogroups.GeneCount.tsv > Orthogroups.GeneCount_fixed.tsv

# replace spaces with tabs
sed -e 's/ /\t/g' Orthogroups.GeneCount_fixed.tsv > Orthogroups.GeneCount_fixed_1.tsv

# next task is to append a column in front of the text file, I did this manually using vi editor
##############################
# Enter Visual Mode.
# Select every line except the header line at the beginning of the line.
# Press "Shift + I" to enter Insert mode.
# Type "(null)" and add a new tab at the end.
# Press escape twice, it should add the new column to every selected line.
##############################

# Then, change the species name to simpler names in all files!!!!!

# After we are done fixing the format, let's filter the orthogroup count file
python /pickett_flora/software/CAFE/tutorial/clade_and_size_filter.py -i Orthogroups.GeneCount_fixed_1.tsv -o filtered_gene_families.txt -s

# then count the number of alignments
ln -s ../57_orthofinder/proteomes/OrthoFinder/Results_Nov01_1/WorkingDirectory/Alignments_ids/SpeciesTreeAlignment.fa .
python length_seq.py SpeciesTreeAlignment.fa
# 1714857

# create r8s file
cp ../57_orthofinder/proteomes/OrthoFinder/Results_Nov01_1/Species_Tree/SpeciesTree_rooted.txt .
conda activate py_2.7
python2 /pickett_flora/software/CAFE/tutorial/prep_r8s.py -i SpeciesTree_rooted.txt -o r8s_ctl_file.txt -s 1714857 -p 'Qrobur,Qrubra' -c '46'
/pickett_flora/software/r8s1.81/src/r8s -b -f r8s_ctl_file.txt > r8s_tmp.txt
tail -n 1 r8s_tmp.txt | cut -c 16- > ultrametric_tree.txt

# run cafe
/pickett_flora/software/CAFE/bin/cafexp -i filtered_gene_families.txt -t ultrametric_tree.txt

# run cafe
/pickett_flora/software/CAFE/bin/cafexp -i filtered_gene_families.txt -t ultrametric_tree.txt

# extract significant families at p value of 0.01 
awk '$2 < .01 {print $0}' Base_family_results > Sig_at_p.01.txt

# go to the results directory and extract expanding gene families for Q. rubra
cat Base_change.tab | cut -f 1,6 | grep "+[1-9]" > Q_rubra_expanded_gene_families.txt

# extract contracting gene families for Q. rubra
cat Base_change.tab | cut -f 1,6 | grep "-" > Qrubra_contracted_gene_families.txt

#############################################
# Then, I used the orthogroup names to extract the Qrubra genes involved in expanding and contracting gene families at sig.
# p value of 0.01. Next, I used those Q rubra gene names to extract the arabidopsis gene names to use in GO analyses.
ln -s ../../../../quercus_rubra_genome/q_rubra_v1.1/annotation/Qrubra_687_v2.1.annotation_info.txt .

# expanding annotation
cat q_rubra_sig_0.01_expanding_gene_families.txt | while read line; do grep $line Qrubra_687_v2.1.annotation_info.txt ; done >> q_rubra_sig_0.01_expanding_gene_families_annotation.txt
grep -Eo "AT[0-9].+" q_rubra_sig_0.01_expanding_gene_families_annotation.txt | cut -f 1 > q_rubra_expanding_AT_gene_names.txt

# contracting annotation
cat q_rubra_sig_0.01_contracting_gene_families.txt | while read line; do grep $line Qrubra_687_v2.1.annotation_info.txt ; done >> q_rubra_contracting_annotation.txt
grep -Eo "AT.+" q_rubra_contracting_annotation.txt | cut -f 1 > q_rubra_contracting_AT_gene_names.txt

#############################################
# Extract genes from expanding and contracting gene families
#############################################

# Feb 16, 2023

# soft link proteins seq file
ln -s ../../../../quercus_rubra_genome/q_rubra_v2.1/annotation/Qrubra_687_v2.1.protein.fa .

# using the gene names for expanding gene families extract the proteins seqs
ln -s ../../../../scripts/extract_seqs.py .
python extract_seqs.py Qrubra_687_v2.1.protein.fa q_rubra_sig_0.01_expanding_gene_families.txt Qrubra_proteins_expanding_sig_0.01.fa unmapped.fa
```

**IMPORTANT UPDATE** - The way I calculated the expanded and contracted gene families previously is wrong. I didn't take into account the specific probabiliies of Q rubra and that's in another file output by CAFE. Dr. Staton pointed this out while doing CAFE analysis on white oak paper. These results are published now so we can't do anything about it but please no one else should repeat this mistake.
```bash
# for rubra extract the first column and 6th column
cut -f 1,6 Base_branch_probabilities.tab > rubra_probabilities.tsv

# extract significant families (p<0.05)
awk '$2 < .05 {print $0}' rubra_probabilities.tsv > rubra_sig_0.05.tsv

# extract significant families (p<0.01)
awk '$2 < .01 {print $0}' rubra_probabilities.tsv > rubra_sig_0.01.tsv

# Then, after extracting these rubra significant families, I should have calculated which of them are expanding or contracting.
```

## 13. Number of SVs in red oak genome
Base directory - `/pickett_flora/projects/quercus_rubra/version_2/2.1.0/analyses/56_SVs_red_oak_genome`  
Commands used -
```bash
# Oct 20, 2022

# Find how many structural variants are there between red oak primary and alt haplotype

# soft link primary hap
ln -s ../../../../quercus_rubra_genome/q_rubra_v2.1/assembly/Qrubra_687_v2.0.fa* .

# soft link pacbio reads
ln -s ../../../../raw_data/clr_pacbio/m54103_20012* .

# concatenate pacbio reads
cat *gz > red_oak_clr_pacbio.fastq.gz

# map reads to genome
conda activate minimap2 #v2.24-r1122
minimap2 -ax map-pb -t 10 Qrubra_687_v2.0.fa red_oak_clr_pacbio.fastq.gz  > aln.sam

# convert to sorted bam
conda activate samtools #v1.16
samtools sort -@ 10 -o aln_sorted.bam aln.sam

# index bam file
samtools index -@ 10 aln_sorted.bam

# remove sam file to save space
rm aln.sam

# call structural varaints using sniffles
conda activate sniffles #v2.0.7
sniffles --minsvlen 10000 --threads 10 --input aln_sorted.bam --reference Qrubra_687_v2.0.fa --vcf output.vcf

# then i want to filter SVs which have at least 5 reads supporting reference and 30 reads supporting alt hap but this command does not work
conda activate bcftools
bcftools query -f "FORMAT/DR>=5 & FORMAT/DV>=5" output.vcf > output_dp_30.vcf

# stats
bcftools stats output_dp_5.vcf > output_dp_5.vcf.stats

# Number of SVs - 3,133
```

## 14. rDNA red oak genome
Base directory - `/pickett_flora/projects/quercus_rubra/version_2/2.1.0/analyses/24_rdna`  
Commands used - 
```bash
spack load hmmer@2.3.2

/staton/software/rnammer-1.2/rnammer \
	-S euk \
	-m tsu,ssu,lsu \
	-h q_rubra_rRNA.hmm \
	-f q_rubra_rRNA.fasta \
	-gff q_rubra_rRNA.gff \
	< Qrubra_687_v2.0.fa
```

## 15. Syri figure - rubra, lobata, mongolica
Base directory - `/pickett_flora/projects/quercus_rubra/version_2/2.1.0/analyses/53_rubra_lobata_mongolica_syri`  
Commands used - 
```bash
# Sep 20, 2022
# Align lobata to rubra to mongolica

# lobata rubra
conda activate minimap2
minimap2 -ax asm10 -t 10 --eqx lobata_chrs.fa Qrubra_corrected_directions_v2.1.fa > lobata_rubra.sam

# sam to sorted bam
conda deactivate && conda activate samtools
samtools sort -@ 10 -O BAM lobata_rubra.sam > lobata_rubra_sorted.bam

# rubra mongolica
minimap2 -ax asm10 -t 10 --eqx Qrubra_corrected_directions_v2.1.fa q_mongolica_chrs.fa > rubra_mongolica.sam

# sam to sorted bam
conda deactivate && conda activate samtools
samtools sort -@ 10 -O BAM rubra_mongolica.sam > rubra_mongolica_sorted.bam

# syri lobata rubra
conda deactivate && conda activate syri
syri -c lobata_rubra_sorted.bam -r lobata_chrs.fa -q Qrubra_corrected_directions_v2.1.fa -F B --prefix lobata_rubra &

# syri rubra mongolica
syri -c rubra_mongolica_sorted.bam -r Qrubra_corrected_directions_v2.1.fa -q q_mongolica_chrs.fa -F B --prefix rubra_mongolica &

# plot
conda deactivate && conda activate plotsr
plotsr --sr lobata_rubrasyri.out --sr rubra_mongolicasyri.out --genomes genomes.txt --chrord chr_order.txt -R -W 10 -d 300 -o lobata_rubra_mongolica_syri.png
```

## 16. Circos plot - red oak primary vs alternate hap
Base directory - `/pickett_flora/projects/quercus_rubra/version_2/2.1.0/analyses/14_primary_vs_alt_haplotype_circos`  
Commands used - 
```bash
# soft link all required files
# genomes
ln -s ../../../../quercus_rubra_genome/q_rubra_v2.0/Quercus_rubra_altChrs_V2_release/ .
ln -s ../../../../quercus_rubra_genome/q_rubra_v2.0/Quercus_rubra_altChrs_V2_release/Quercus_rubra_altChrs/sequences/Quercus_rubra_altChrs.mainGenome.fasta .

# gff files
ln -s ../../../../quercus_rubra_genome/q_rubra_v2.1/annotation/Qrubra_687_v2.1.gene.gff3 .
ln -s ../../../../quercus_rubra_genome/q_rubra_alt_hap_v1.1_annotation/QrubraAltHapv1.1.gene.gff3 .

# protein fasta files
ln -s ../../../../quercus_rubra_genome/q_rubra_v2.1/annotation/Qrubra_687_v2.1.protein.fa .
cp ../../../../quercus_rubra_genome/q_rubra_alt_hap_v1.1_annotation/QrubraAltHapv1.1.allTrs.pep.fa .

# create database
/pickett_flora/software/ncbi-blast-2.11.0+/bin/makeblastdb -in Qrubra_687_v2.1.protein.fa -dbtype prot

# run blast
/pickett_flora/software/ncbi-blast-2.11.0+/bin/blastp -query QrubraAltHapv1.1.allTrs.pep.fa -db Qrubra_687_v2.1.protein.fa -out q_rubra_primary_vs_alt_protein_blast_results -outfmt 6 -num_threads 20

# unique blast hits
python filter_BLAST_for_uniq_hits.py q_rubra_primary_vs_alt_protein_blast_results

# karyotype main genome
python karyotype_q_rubra.py
head -12 karyotype_q_rubra.txt > karyotype_q_rubra_chromosomes.txt

# karyotype alt genome
python karyotype_q_rubra_alt.py

# links file
python links.py q_rubra_primary_vs_alt_protein_blast_results.uniq Qrubra_687_v2.1.gene.gff3 QrubraAltHapv1.1.gene.gff3 links.txt

# have to change chr names
sed -i 's/Qrubra_Chr/Chr/g' links.txt
sed -i 's/Qr_alt_Chr/Hap2_Chr/g' links.txt

#################################
# Next we will try to plot repeat density heatmap on circos plot as ideogram
#################################

# soft link primary assembly repeat gff3 file
ln -s ../../../../quercus_rubra_genome/q_rubra_v2.1/annotation/Qrubra_687_v2.1.repeatmasked_assembly_v2.0.gff3 .

# soft link alternate assembly repeat gff3 file
ln -s ../../../../quercus_rubra_genome/q_rubra_alt_hap_v1.1_annotation/Quercus_rubra_altChrs.mainGenome.repeatMasked.gff .

# take the main 12 chrs
grep 'LG1\|LG2\|LG3\|LG4\|LG5\|LG6\|LG7\|LG8\|LG9' Qrubra_687_v2.1.repeatmasked_assembly_v2.0.gff3 > Qrubra_primary_chrs_repeats.gff3
grep 'LG1\|LG2\|LG3\|LG4\|LG5\|LG6\|LG7\|LG8\|LG9' Quercus_rubra_altChrs.mainGenome.repeatMasked.gff > Quercus_rubra_altChrs_repeat.gff

# have to create a conda env to run Density Map
conda create -n density_map
conda activate density_map
conda install -c bioconda perl-gd-svg

# run command
perl /pickett_flora/software/DensityMap/DensityMap.pl -i Qrubra_primary_chrs_repeats.gff3 -ty 'similarity=fused' -o repeats_hap1.svg -ba white -sc 20000 -sh 100

# then make circos plot
conda activate circos
circos -conf q_rubra_hap1_vs_hap2_proteins.circos.conf
```

## 17. QTL - bud break and marcescence
Base directory - `/pickett_flora/projects/quercus_rubra/version_2/2.1.0/analyses/33_QTL_bud_break_and_marcescence`  
Commands used - 
```
# soft link gff3 file
ln -s ../../../../quercus_rubra_genome/q_rubra_v2.1/annotation/Qrubra_687_v2.1.gene.gff3

# count number of attributes
cat Qrubra_687_v2.1.gene.gff3 | grep -v "^#" | cut -f 3 | sort | uniq -c

# pull out genes only for bud break QTL
awk -F "\t" '{if(($1 == "LG6") && ($4 >= 30610000 && $5 <= 37080000)) {print}}' Qrubra_687_v2.1.gene.gff3 | grep "gene" > Qrubra_687_v2.1_gene_LG6_30.61-37.08Mb.gff3

# NOTE - There are 276 genes in this region

# pull out genes for Marcescence QTL region
awk -F "\t" '{if(($1 == "LG8") && ($4 >= 415000 && $5 <= 2185000)) {print}}' Qrubra_687_v2.1.gene.gff3 | grep "gene" > Qrubra_687_v2.1_gene_LG8_415kb-2.185Mb.gff3

# NOTE - There are 81 genes in this region

# pull out IDs from LG6
cut -f 9 Qrubra_687_v2.1_gene_LG6_30.61-37.08Mb.gff3 | cut -d ";" -f1 | cut -c 4- | cut -c 4-18 > bud_break_QTL_proteins.txt

# pull out IDs from LG8
cut -f 9 Qrubra_687_v2.1_gene_LG8_415kb-2.185Mb.gff3 | cut -d ";" -f1 | cut -c 4- | cut -c 4-18 > marcescene_QTL_proteins.txt

# Then, I created a python script to extract proteins seqs

# Bud break QTLs
python extract_proteins.py Qrubra_687_v2.1.protein.fa bud_break_QTL_proteins.txt match.fa unmatch.fa
mv match.fa bud_break_proteins_seq.fa

# Marsescence QTLs
python extract_proteins.py Qrubra_687_v2.1.protein.fa marcescene_QTL_proteins.txt match.fa unmatch.fa
mv match.fa marcescence_protein_seq.fa

# tried a bunch of commands to extract gene ids
grep -f bud_break_QTL_proteins.txt Qrubra_687_v2.1.annotation_info.txt > bud_break_annotation.txt
grep -f marcescene_QTL_proteins.txt Qrubra_687_v2.1.annotation_info.txt > marcescence_annotaton.txt

grep -Eo "GO\:[[:digit:]]+" bud_break_annotation.txt | sort | uniq > bud_break_GO_terms.txt
grep -Eo "GO\:[[:digit:]]+" marcescence_annotaton.txt | sort | uniq > marcescence_GO_terms.tx
grep -Eo "K[[:digit:]]+" bud_break_annotation.txt | sort | uniq > bud_break_KEGG.txt
grep -Eo "K[[:digit:]]+" marcescence_annotaton.txt | sort | uniq > marcescence_KEGG.txt

# delete database
rm nr.gz
```

## 18. Pfam
Base directory - `/pickett_flora/projects/quercus_rubra/version_2/2.1.0/analyses/23_pfam_primary_hap`  
Commands used - 
```bash
# download and install hmmer
wget http://eddylab.org/software/hmmer/hmmer.tar.gz
tar -xzf hmmer.tar.gz
cd hmmer-3.3.2/
./configure
make

# first we have to download pfam database files
wget http://ftp.ebi.ac.uk/pub/databases/Pfam/releases/Pfam34.0/Pfam-A.hmm.gz
wget http://ftp.ebi.ac.uk/pub/databases/Pfam/releases/Pfam34.0/Pfam-A.hmm.dat.gz

# generate binary files
hmmpress Pfam-A.hmm

# add binaries to PATH
export PATH=/home/bkapoor/PfamScan/hmmer-3.3.2/src:$PATH

# run pfam
conda activate pfam
pfam_scan.pl -fasta Qrubra_687_v2.1.protein.fa -dir /home/bkapoor/PfamScan/ -outfile q_rubra_pfam.txt
```

## 19. Genetic map to primary hap red oak RIdeogram
Base directory - `/pickett_flora/projects/quercus_rubra/version_2/2.1.0/analyses/32_genetic_map_to_assembly_Rideogram`  
Commands used -
```
# Here, I blast red oak genetic map to red oak assembly. The red oak genetic map fasta file consists of 952 markers. The original file downloaded from Konar et al 2017 has 957 markers and 5 of those do not have sequence information. This analyses will go into the manuscript.

# soft link the genome
ln -s ../../../../quercus_rubra_genome/q_rubra_v2.1/assembly/Qrubra_687_v2.0.fa .

# create database
makeblastdb -in Qrubra_687_v2.0.fa -dbtype nucl

# run blast command
blastn -query red_oak_genetic_map_clean.fasta -db Qrubra_687_v2.0.fa -out red_oak_genetic_map_vs_genome.tsv -evalue 0.000000000000001 -outfmt 6

# soft link python script to filter for unique hits
ln -s ../../../../scripts/filter_Blast_for_uniq_hits.py .

# run script on blast results
python filter_Blast_for_uniq_hits.py red_oak_genetic_map_vs_genome.tsv

# Then, scp .uniq file to local computer and do rest of the analysis in R
```
[Here](https://github.com/statonlab/StatonLabDocs/blob/main/Red%20oak%20genome/R%20scripts/q_rubra_genetic_map_vs_genome_RIdeogram.Rmd) are the R codes used to generate the RIdeogram figure.

## 20. Disease resistance gene prediction tool
So, we wanted to know how many and what types of PRGs (Plant Receptor Genes) are present in oak species (rubra, robur, lobata, mongolica, and gilva).  
Base directory - `/pickett_flora/projects/quercus_rubra/version_2/2.1.0/analyses/64_disease_resistance_gene_family_analysis`  
Commands used -
```
# get all the protein fasta files for 4 oak species

# got the drago2 api from this github repo - https://github.com/sequentiabiotech/DRAGO2-API

# run command
bash drago2api.sh Qrob_PM1N_CDS_aa_20161004.fa > robur_PRG.txt

# run command for each proteome

# count number of R genes in each file like this
cut -f 1 rubra_PRG.txt | uniq | wc -l

# count different types of R genes in each file like this
# NBS-TNL
awk -F '\t' '!seen[$1]++' rubra_PRG.txt | grep -w -c "TNL"

#NBS-TN
awk -F '\t' '!seen[$1]++' rubra_PRG.txt | grep -w -c "TN"

# For some proteomes, you might get an 'Error'. That might be because you that protein seqs file have special characters in their header #lines. Remove those special characters using sed like this.
sed -s 's/-//g' q_gilva_proteins.fa > q_gilva_proteins_fixed.fa
sed -i 's/_//g' q_gilva_proteins_fixed.fa 
sed -i 's/\.//g' q_gilva_proteins_fixed.fa
```
It looks like mongolica has lowest number of R genes and gilva being the second lowest. Number of R genes in rubra is comparable to lobata and robur. These results support the hypothesis that disease resistance gene families are getting expanded in American and European oaks as compared to Asian oaks.

## 21. Gene set enrichment analysis
Okay, so after looking at tons of tools available and reading different documentations, this is the way I am going to do the enrichment analysis on a set of protein sequences. I have a set of protein sequences for red oak which are species specific orthologs (determined by the OrthoFinder analysis). We want to see if there are any GO terms associated with these proteins that are over-represented in this protein set. We will run EnTap on the protein seqs. I have run entap before but this time we will specify a level of GO term (3 or above, and 4 or above). The purpose of specifying of a level is to filter out some overly common GO terms (umbrella terms, I think). There is surely a better way to explain this and I know I am not doing a good job right now. Anyways, let's run EnTap on this protein seq fasta file.  

Base directory - `/pickett_flora/projects/quercus_rubra/version_2/2.1.0/analyses/67_EnTAP_rubra_specific_genes_orthogroups`  

**NOTE** - Before running EnTap, you will have to change your config file. So, go to the EnTAP software directory, copy the config file to a new file and change the level of ontology there.  

Commands used -
```bash
# load dependencies
spack load diamond
spack load rsem
spack load interproscan
spack load transdecoder

# run EnTap
# NOTE - there is a space between -- and level otherwise it won't run!
/pickett_flora/software/EnTAP-v0.10.8-beta/EnTAP \
	--runP \
	-i ./rubra_specific_genes.fa \
	--ini /pickett_flora/software/EnTAP-v0.10.8-beta/entap_config_level_3_or_above.ini \
	-d /pickett_flora/software/EnTAP-v0.10.8-beta/bin/uniprot_sprot.dmnd \
	-d /pickett_flora/software/EnTAP-v0.10.8-beta/bin/uniprot_trembl_plants.dmnd \
	-d /pickett_flora/software/EnTAP-v0.10.8-beta/bin/refseq_plant.dmnd \
	-t 20

mv entap_outfiles entap_outfiles_level_3_and_above

# run EnTAP at level 4 or above
/pickett_flora/software/EnTAP-v0.10.8-beta/EnTAP \
        --runP \
        -i ./rubra_specific_genes.fa \
        --ini /pickett_flora/software/EnTAP-v0.10.8-beta/entap_config_level_4_or_above.ini \
        -d /pickett_flora/software/EnTAP-v0.10.8-beta/bin/uniprot_sprot.dmnd \
        -d /pickett_flora/software/EnTAP-v0.10.8-beta/bin/uniprot_trembl_plants.dmnd \
        -d /pickett_flora/software/EnTAP-v0.10.8-beta/bin/refseq_plant.dmnd \
        -t 10

mv entap_outfiles entap_outfiles_level_4_and_above
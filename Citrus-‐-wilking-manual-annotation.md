After the citrus genomes were fixed, I manually annotated the Wilking primary and alternate haps again. Documentation below for primary hap.

<details><summary> 1. RepeatModeler </summary>
<p>

Base directory - `/pickett_flora/projects/citrus/c_reticulata/Wilking/analyses_v1.3.0/1_repeatmodeler`

Commands used - 
```bash
# soft link v1.3.0
ln -s ../../../../raw_data/new_genomes_092123/4_wilking/v1.3.0/wilking* .

# run repeatmodeler v2.0.5
conda activate repeatmodeler

# primary
BuildDatabase -name wilking_primary_v1.3.0 -engine ncbi wilking_primary_v1.3.0.fasta
RepeatModeler -threads 10 -database wilking_primary_v1.3.0 >& wilking_primary.log

# alternate
BuildDatabase -name wilking_alternate_v1.3.0 -engine ncbi wilking_alternate_v1.3.0.fasta
RepeatModeler -threads 10 -database wilking_alternate_v1.3.0 >& wilking_alternate.log
```

</details>
</p>

***

<details><summary> 2. RepeatMasker </summary>
<p>

Base directory - `/pickett_flora/projects/citrus/c_reticulata/Wilking/analyses_v1.3.0/2_repeatmasker/1_primary`

Commands used -
```bash
# soft link wilking repeat families
ln -s ../../1_repeatmodeler/wilking_primary_v1.3.0-families.fa

# soft link eucotylidons repeat families
ln -s /pickett_flora/software/RepeatMasker-4.1.2-p1/Libraries/eudicotyledons-rm.fa .

# combine
cat wilking_primary_v1.3.0-families.fa eudicotyledons-rm.fa > wilking_primary_v1.3.0_repeats_total.fa

# run repeatmasker v4.1.5
conda activate repeatmasker

RepeatMasker \
	-lib wilking_primary_v1.3.0_repeats_total.fa \
	-e rmblast \
	-pa 15 \
	-nolow \
	-xsmall \
	-norna \
	-gff wilking_primary_v1.3.0.fasta \
	>& wilking_primary_v1.3.0.out
```

</details>
</p>

***

<details><summary> 3. STAR - Mapping RNA reads </summary>
<p>

Base directory - `/pickett_flora/projects/citrus/c_reticulata/Wilking/analyses_v1.3.0/3_map_RNA_seq/1_primary`

Commands used - 
```bash
# soft link RNA reads
ln -s /pickett_flora/projects/citrus/raw_data/RNASEQ_Chandrika_hybrids_from_UCD/*.fastq* .

# cat R1
cat *R1* > citrus_R1.fastq
gzip citrus_R1.fastq

# cat R2
cat *R2* > citrus_R2.fastq
gzip citrus_R2.fastq

# remove soft links
rm *fastq*

# activate star and generate genome index
conda activate star #v2.7.11b

STAR --runMode genomeGenerate --genomeDir ./genome_index/ --genomeSAindexNbases 13 --genomeFastaFiles wilking_primary_v1.3.0.fasta.masked --runThreadN 20

# map RNA reads
STAR \
	--genomeDir ./genome_index/ \
	--readFilesIn Chandrika_hybrids_R1_001.fastq.gz Chandrika_hybrids_R2_001.fastq.gz \
	--readFilesCommand zcat \
	--outFileNamePrefix wilking_primary_v1.3.0 \
	--outSAMtype BAM SortedByCoordinate \
	--outSAMstrandField intronMotif \
	--limitBAMsortRAM 169396749626 \
	--runThreadN 20 \
	>& star.out
```

</details>
</p>

***

<details><summary> 4. BRAKER - RNA seq and protein seq evidence </summary>
<p>

Base directory - `/pickett_flora/projects/citrus/c_reticulata/Wilking/analyses_v1.3.0/4_braker/1_primary`

Commands used -
```
# soft link viridiplantae db
ln -s ../../../../../c_australis/analyses/3_braker_primary/Viridiplantae.fa .

# soft link new manual protein db (more citrus species)
ln -s ../../../../../raw_data/protein_database/proteins_v2.fasta .

# remove * at the end of each seq
sed 's/\*$//' proteins_v2.fasta > proteins_v2_corrected.fasta 

# concat
cat Viridiplantae.fa proteins_v2_corrected.fasta > complete_proteins_v2.fasta

# just keep ids, braker is finicky about spaces in headers
conda activate seqkit
seqkit seq -i complete_proteins_v2.fasta > complete_proteins_v2_ids.fasta

# build braker image
conda activate singularity_3.8.7
singularity build braker3.sif docker://teambraker/braker3:latest
singularity exec braker3.sif braker.pl

# braker sif
export BRAKER_SIF=/pickett_flora/projects/citrus/c_reticulata/Wilking/analyses_v1.3.0/4_braker/1_primary/braker3.sif 

# interactive shell
singularity shell -B /pickett_flora/projects/citrus/c_reticulata/Wilking/analyses_v1.3.0/4_braker/1_primary braker3.sif 
echo $AUGUSTUS_CONFIG_PATH

# run this in container and on bash shell (outside container)
export AUGUSTUS_CONFIG_PATH=~/augustus_data

# copy fasta and bam files, soft links don't work
cp ../../3_map_RNA_seq/1_primary/wilking_primary_v1.3.0.fasta.masked .
cp ../../3_map_RNA_seq/1_primary/wilking_primary_v1.3.0Aligned.sortedByCoord.out.bam .

# run braker3
mkdir braker_outfiles
singularity exec -B ${PWD} ${BRAKER_SIF} braker.pl --genome=wilking_primary_v1.3.0.fasta.masked --bam=wilking_primary_v1.3.0Aligned.sortedByCoord.out.bam --prot_seq=complete_proteins_v2_ids.fasta --workingdir=braker_outfiles/ --gff3 --useexisting --threads 10 --AUGUSTUS_CONFIG_PATH $AUGUSTUS_CONFIG_PATH --species=Citrus_reticulata
```

Primary Hap genes predicted - 28,478

Alternate Hap genes predicted - 28,472

Primary hap BUSCO scores -
```
# BUSCO version is: 5.4.3 
# The lineage dataset is: embryophyta_odb10 (Creation date: 2024-01-08, number of genomes: 50, number of BUSCOs: 1614)
# Summarized benchmarking in BUSCO notation for file /pickett_flora/projects/citrus/c_reticulata/Wilking/analyses_v1.3.0/4_braker/1_primary/braker_outfiles/braker.aa
# BUSCO was run in mode: proteins

	***** Results: *****

	C:92.7%[S:80.1%,D:12.6%],F:1.6%,M:5.7%,n:1614	   
	1496	Complete BUSCOs (C)			   
	1293	Complete and single-copy BUSCOs (S)	   
	203	Complete and duplicated BUSCOs (D)	   
	26	Fragmented BUSCOs (F)			   
	92	Missing BUSCOs (M)			   
	1614	Total BUSCO groups searched		   

Dependencies and versions:
	hmmsearch: 3.1
	busco: 5.4.3
```

Alternate hap BUSCO scores -
```
# BUSCO version is: 5.4.3 
# The lineage dataset is: embryophyta_odb10 (Creation date: 2024-01-08, number of genomes: 50, number of BUSCOs: 1614)
# Summarized benchmarking in BUSCO notation for file /pickett_flora/projects/citrus/c_reticulata/Wilking/analyses_v1.3.0/4_braker/2_alternate/braker_outfiles/braker.aa
# BUSCO was run in mode: proteins

	***** Results: *****

	C:93.2%[S:79.4%,D:13.8%],F:1.5%,M:5.3%,n:1614	   
	1503	Complete BUSCOs (C)			   
	1281	Complete and single-copy BUSCOs (S)	   
	222	Complete and duplicated BUSCOs (D)	   
	24	Fragmented BUSCOs (F)			   
	87	Missing BUSCOs (M)			   
	1614	Total BUSCO groups searched		   

Dependencies and versions:
	hmmsearch: 3.1
	busco: 5.4.3
```

</details>
</p>

***

<details><summary> 5. EnTap - functional annotation </summary>
<p>

Base directory - `/pickett_flora/projects/citrus/c_reticulata/Wilking/analyses_v1.3.0/5_entap/1_primary`

Commands used - 
```bash
# remove * at the end
sed 's/*$//' wilking_primary_v1.3.a1_proteins.fasta > wilking_primary_v1.3.a1_proteins_corrected.fasta

# run entap
conda activate singularity_3.8.7

singularity shell -B $PWD -B /pickett_flora/projects/citrus/containers/1_Entap_v1.0.1/ /pickett_flora/projects/citrus/containers/1_Entap_v1.0.1/entap.sif

EnTAP \
	--runP \
	-t 10 \
	-i ./wilking_primary_v1.3.a1_proteins_corrected.fasta \
	-d /pickett_flora/projects/citrus/containers/1_Entap_v1.0.1/config_out_dir/bin/eggnog4.dmnd \
	-d /pickett_flora/projects/citrus/containers/1_Entap_v1.0.1/config_out_dir/bin/uniprot_sprot.dmnd \
	-d /pickett_flora/projects/citrus/containers/1_Entap_v1.0.1/config_out_dir/bin/uniprot_trembl_plants.dmnd \
	-d /pickett_flora/projects/citrus/containers/1_Entap_v1.0.1/config_out_dir/bin/eggnog_proteins.dmnd \
	--ini /pickett_flora/projects/citrus/containers/1_Entap_v1.0.1/entap_config.ini

# better file name
mv annotated_without_contam.tsv wilking_primary_v1.3.a1_annot.tsv
```

Primary Hap EnTap results -
```
------------------------------------------------------
Final Annotation Statistics
------------------------------------------------------
Total Input Sequences: 28478
Similarity Search
        Total unique sequences with an alignment: 26276 (92.27% of total input sequences)
                Total alignments flagged as a contaminant: 0 (0.00% of total unique alignments)
                Total alignments NOT flagged as a contaminant: 26276 (100.00% of total unique alignments)
        Total unique sequences without an alignment: 2202 (7.73% of total input sequences)
Gene Families
        Total unique sequences with family assignment: 27243 (95.66% of total input sequences)
        Total unique sequences without family assignment: 1235 (4.34% of total input sequences)
        Total unique sequences with at least one GO term: 143 (0.50% of total input sequences)
        Total unique sequences with at least one pathway (KEGG) assignment: 19 (0.07% of total input sequences)
Totals
        Total retained sequences (after filtering and/or frame selection): 28478
        Total unique sequences annotated (similarity search alignments only): 30 (0.11% of total retained)
        Total unique sequences annotated (gene family assignment only): 997 (3.50% of total retained)
        Total unique sequences annotated (gene family and/or similarity search): 27273 (95.77% of total retained)
                Total alignments flagged as a contaminant (gene family and/or similarity search): 0 (0.00% of total unique alignments)
                Total alignments NOT flagged as a contaminant (gene family and/or similarity search): 26276 (100.00% of total unique alignments)
        Total unique sequences unannotated (gene family and/or similarity search): 1205 (4.23% of total retained)
```

Alternate hap EnTAP results -
```
------------------------------------------------------
Final Annotation Statistics
------------------------------------------------------
Total Input Sequences: 28472
Similarity Search
        Total unique sequences with an alignment: 26243 (92.17% of total input sequences)
                Total alignments flagged as a contaminant: 0 (0.00% of total unique alignments)
                Total alignments NOT flagged as a contaminant: 26243 (100.00% of total unique alignments)
        Total unique sequences without an alignment: 2229 (7.83% of total input sequences)
Gene Families
        Total unique sequences with family assignment: 27124 (95.27% of total input sequences)
        Total unique sequences without family assignment: 1348 (4.73% of total input sequences)
        Total unique sequences with at least one GO term: 134 (0.47% of total input sequences)
        Total unique sequences with at least one pathway (KEGG) assignment: 19 (0.07% of total input sequences)
Totals
        Total retained sequences (after filtering and/or frame selection): 28472
        Total unique sequences annotated (similarity search alignments only): 27 (0.09% of total retained)
        Total unique sequences annotated (gene family assignment only): 908 (3.19% of total retained)
        Total unique sequences annotated (gene family and/or similarity search): 27151 (95.36% of total retained)
                Total alignments flagged as a contaminant (gene family and/or similarity search): 0 (0.00% of total unique alignments)
                Total alignments NOT flagged as a contaminant (gene family and/or similarity search): 26243 (100.00% of total unique alignments)
        Total unique sequences unannotated (gene family and/or similarity search): 1321 (4.64% of total retained)
```

</details>
</p>

***
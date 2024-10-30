Identifying candidate genes for blight resistance from by intersecting independently derived data sets.

Originally Jiali worked with Fan and Tetyana on this, now we (Meg, Matt, and Beant) need to finish this up.

All the relevant data, manuscript etc. are present [here](https://drive.google.com/drive/folders/1l6_ehzOacl4R6y5g0FIHw5e_R4GXU1tr?usp=drive_link).

## 1. Genes in the QTLs intersecting selective sweep intervals (Lead - Beant, Assist - Matt and Meg)
Objective - To find the genes that are in the intersection region of QTLs (provided by Fan) and selective sweep data (present in the google drive folder).  

### Step 1. Extract contig names for each QTL
Base directory - `/pickett_flora/projects/chestnut_blight/analyses/1_QTL_overlap_selective_sweeps`  
Commands used -
```bash
# ----------------------------
# EXTRACT CONTIGS PRESENT IN EACH QTLS
# ----------------------------

# download genome assembly published in Staton et al 2020 (Note - There are multiple versions of this genome available, this is the right one!)
wget https://www.ncbi.nlm.nih.gov/assembly/GCA_000763605.2

# save contigs names in a separate text file
grep "^>" GCA_000763605.2_ASM76360v2_genomic.fna | cut -d " " -f 6 | sed 's/,$//' > contigs_list.txt

# let's find the contigs that exists in each QTL and put them in a separate file

# QTL 1 (lcl_contig0005337 to lcl_contig0000744)
sed -n '/lcl_contig0000744/,/lcl_contig0005337/p' contigs_list.txt > qtl_id_1_chr_1_contigs.txt

# QTL 2 (lcl_contig0003046 to lcl_contig0000200)
sed -n '/lcl_contig0000200/,/lcl_contig0003046/p' contigs_list.txt > qtl_id_2_chr_1_contigs.txt

# QTL 3 (lcl_contig0002248 to lcl_contig0001625)
sed -n '/lcl_contig0001625/,/lcl_contig0002248/p' contigs_list.txt > qtl_id_3_chr_2_contigs.txt

# QTL 4 (lcl_contig0001792 to lcl_contig0007923)
sed -n '/lcl_contig0001792/,/lcl_contig0007923/p' contigs_list.txt > qtl_id_4_chr_2_contigs.txt

# QTL 5 (lcl_contig0013323 to lcl_contig0000176)
sed -n '/lcl_contig0000176/,/lcl_contig0013323/p' contigs_list.txt > qtl_id_5_chr_2_contigs.txt

# QTL 6 (lcl_contig0000883 to lcl_contig0000883) just one contig
grep "lcl_contig0000883" contigs_list.txt > qtl_id_6_chr_3_contigs.txt

# QTL 7 (lcl_contig0013336 to lcl_contig0013336) just one contig
grep "lcl_contig0013336" contigs_list.txt > qtl_id_7_chr_4_contigs.txt

# QTL 8 (lcl_contig0004089 to lcl_contig0002895)
sed -n '/lcl_contig0002895/,/lcl_contig0004089/p' contigs_list.txt > qtl_id_8_chr_5_contigs.txt

# QTL 9 (lcl_contig0013207 to lcl_contig0000238)
sed -n '/lcl_contig0000238/,/lcl_contig0013207/p' contigs_list.txt > qtl_id_9_chr_5_contigs.txt

# QTL 10 (lcl_contig0003825 to lcl_contig0000992)
sed -n '/lcl_contig0000992/,/lcl_contig0003825/p' contigs_list.txt > qtl_id_10_chr_5_contigs.txt

# QTL 11 (lcl_contig0004289 to lcl_contig0000971)
sed -n '/lcl_contig0000971/,/lcl_contig0004289/p' contigs_list.txt > qtl_id_11_chr_6_contigs.txt

# QTL 12 (lcl_contig0002817 to lcl_contig0002817) just one contig
grep "lcl_contig0002817" contigs_list.txt > qtl_id_12_chr_7_contigs.txt

# QTL 13 (lcl_contig0002069 to lcl_contig0002069) just one contig
grep "lcl_contig0002069" contigs_list.txt > qtl_id_13_chr_7_contigs.txt

# QTL 14 (lcl_contig0003608 to lcl_contig0006403)
sed -n '/lcl_contig0003608/,/lcl_contig0006403/p' contigs_list.txt > qtl_id_14_chr_7_contigs.txt

# QTL 15 (lcl_contig0013309 to lcl_contig0003896)
sed -n '/lcl_contig0003896/,/lcl_contig0013309/p' contigs_list.txt > qtl_id_15_chr_8_contigs.txt

# QTL 16 (lcl_contig0000562 to lcl_contig0003006)
sed -n '/lcl_contig0003006/,/lcl_contig0000562/p' contigs_list.txt > qtl_id_16_chr_9_contigs.txt

# QTL 17 (lcl_contig0000725 to lcl_contig0000725) just one contig
grep "lcl_contig0000725" contigs_list.txt > qtl_id_17_chr_11_contigs.txt

# QTL 18 (lcl_contig0001235 to lcl_contig0010285)
sed -n '/lcl_contig0001235/,/lcl_contig0010285/p' contigs_list.txt > qtl_id_18_chr_11_contigs.txt

# QTL 19 (lcl_contig0001780 to lcl_contig0000819)
sed -n '/lcl_contig0000819/,/lcl_contig0001780/p' contigs_list.txt > qtl_id_19_chr_11_contigs.txt

# QTL 20 (lcl_contig0000122 to lcl_contig0001260)
sed -n '/lcl_contig0000122/,/lcl_contig0001260/p' contigs_list.txt > qtl_id_20_chr_12_contigs.txt

# QTL 21 (lcl_contig0001056 to lcl_contig0001056) just one contig
grep "lcl_contig0001056" contigs_list.txt > qtl_id_21_chr_12_contigs.txt

# ----------------------------------------------------------------
```
All the text files are saved [here](https://drive.google.com/drive/folders/1vBmjpzaKUE4S5E0CdZy-8iRVIHtR5OTB?usp=drive_link).

### Step 2. Converting selective sweep data to selective sweep intervals
Base directory - `/pickett_flora/projects/chestnut_blight/analyses/1_QTL_overlap_selective_sweeps/selective_sweep`  

In a meeting with Fan and Tetyana it was decided that we have to filter for Tajima's D value. For dentata, it should be equal to or greater than 0 and for mollissima, it should be greater than or equal to -2 and less than or equal to -1.

I used a python script to perform this task which is present [dentata](https://github.com/statonlab/StatonLabDocs/blob/main/Python%20scripts/selective_sweep_intervals_dentata.py) and [mollissima](https://github.com/statonlab/StatonLabDocs/blob/main/Python%20scripts/selective_sweep_intervals_mollissima.py).  

Commands used -
```bash
# soft link selective sweep data
ln -s ../../../raw_data/1_selective_sweep/* .

# use a python script and bash for loop to generate selective sweep intervals
for i in *pestPG; do python selective_sweep_intervals.py $i interval; done

# concatenate all different files to one single file
cat *tsv > selective_sweep_intervals.tsv
```

### Step 3. Intersection of selective sweep intervals and QTLs contigs
Base directory - `/pickett_flora/projects/chestnut_blight/analyses/1_QTL_overlap_selective_sweeps/intersection`  

I used a python script to perform this task which is present [here](https://github.com/statonlab/StatonLabDocs/blob/main/Python%20scripts/intersection.py).
Commands used - 
```bash
# soft link qtl contigs text files
ln -s ../qtl_id_*txt .

# soft link selective sweep interval file
ln -s ../selective_sweep/selective_sweep_intervals.tsv .

# intersection between QTL contigs and selective sweep intervals
for i in qtl*txt; do python intersection.py selective_sweep_intervals.tsv $i common; done
```

All the tsv files are saved [here](https://drive.google.com/drive/folders/18xEAEq-vznl9sPd0Ug6kXxptt_qNTG12?usp=share_link).

### Step 4. Use gff file to extract genes from the intersection region of QTLs and selective sweep data  
Base directory - `/pickett_flora/projects/chestnut_blight/analyses/3_genes_in_intersection_region`  
Commands used -
```bash
# soft link intersection region contigs
ln -s ../1_QTL_overlap_selective_sweeps/intersection/qtl_id_*inter*tsv .

# soft link gff file
ln -s ../../reference_genome/Castanea_mollissima_scaffolds_v3.4_HQ.gff .

# extract genes only
grep "gene" Castanea_mollissima_scaffolds_v3.4_HQ.gff > cmo_genes.gff

# extract genes from selective sweep and QTL intersection region
for i in *intersection.tsv; do python genes_intersection_region.py cmo_genes.gff $i genes; done

# put genes from all intersected regions into one file
cat *intersection_genes* | sort | uniq > genes_intersection_region.txt
```

**NOTE** - Previous analysis had found that 27,163 genes are found in the intersection region. Now that number is 26,385 which is still way higher than expected.
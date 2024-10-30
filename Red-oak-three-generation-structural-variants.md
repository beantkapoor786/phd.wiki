Since reading the Liu et al 2024 paper, it is evident that genome to genome SV methods can’t be compared to the long read alignment SV methods (which is a limitation and should be mentioned in the discussion section). We decided that we’d go with 3 different long read SV methods (Sniffles2, CuteSV2, and SVIM). Use our filtering pipeline individually and then take an intersection for these three methods. We will compare length deviation and breakpoint deviation across three methods.

Also, I checked and I had deleted all the trimmed read files and bam files to save space so I have to trim them and map the reads again using NGMLR 😬

NOTE - Last time, we missed indels but this time we have the opportunity to include them and let’s do it!!!

### 1. Downsample to 50x coverage
Base directory - `/pickett_flora/projects/quercus_rubra/analyses_SV/1_filtlong`

Commands used for SM1 - 
```bash
ln -s ../../../analyses_parents/1_longQC/1_SM1/SM1_nanopore_reads.fastq.gz .

# run filtlong v0.2.1
bash trim.sh
```

`trim.sh` - 

```bash
target=35250000000
/pickett_flora/software/Filtlong/bin/filtlong --target_bases "$target" SM1_nanopore_reads.fastq.gz | gzip > SM1_50x.fastq.gz
```

### 2. Trim adapters
Base directory - `/pickett_flora/projects/quercus_rubra/analyses_SV/2_trimming`

Commands used for SM1 - 
```bash
conda activate porechop #v0.2.4
porechop -i SM1_50x.fastq.gz -o SM1_50x_trimmed.fastq.gz -v 2 -t 10
```

### 3. Map to red oak chrs using NGMLR
Base directory - `/pickett_flora/projects/quercus_rubra/analyses_SV/3_ngmlr`

Commands used for SM1 -
```bash
/pickett_flora/software/ngmlr-0.2.7/ngmlr \
   -t 10 \
   -r Qrubra_687_v2.0_chrs.fa \
   -q SM1_50x_trimmed.fastq.gz \
   -o SM1_ngmlr.sam \
   -x ont \
   --bam-fix \
   --rg-sm SM1 >& SM1_ngmlr.output &
```

### 4. Sniffles2

Base directory - `/pickett_flora/projects/quercus_rubra/analyses_SV/4_sniffles`

Commands used -
```bash
# soft link sorted bam files
ln -s ../3_ngmlr/1_SM1/SM1_sorted.bam
ln -s ../3_ngmlr/2_SM2/SM2_sorted.bam
ln -s ../3_ngmlr/3_SM1316/SM1316_sorted.bam
ln -s ../3_ngmlr/4_SM1370/SM1370_sorted.bam
ln -s ../3_ngmlr/5_REF/REF_sorted.bam

# index bam files
spack load /r67soln

for f in *bam
do
	samtools index -@ 10 $f &
done

# soft link genome and index file
ln -s ../../quercus_rubra_genome/q_rubra_v2.1/assembly/Qrubra_687_v2.0_chrs.fa* .

# soft link repeat annotation file
ln -s ../../quercus_rubra_genome/q_rubra_v2.1/annotation/Qrubra_687_v2.1.repeatmasked_assembly_v2.0.gff3 

# create repeat bed file
grep -v "^#" Qrubra_687_v2.1.repeatmasked_assembly_v2.0.gff3 | cut -f 1,4,5 > repeats.bed

# create snf files for each sample
conda activate sniffles #v2.4.0

for f in *bam
do
	samplename=$(basename $f | sed 's/_sorted.bam//g')
	echo $samplename
	sniffles --input $f \
       	--snf ${samplename}.snf \
	--reference Qrubra_687_v2.0_chrs.fa \
	--tandem-repeats repeats.bed \
	-t 5 \
	>& ${samplename}.out &
done

# run sniffles in multiple sample mode
sniffles --input SM1.snf SM2.snf SM1316.snf SM1370.snf REF.snf --vcf rubra_pedigree_sniffles.vcf

# stats
conda activate bcftools
bcftools stats rubra_pedigree_sniffles.vcf > rubra_pedigree_sniffles.vcf.stats # 166,926

# remove variants with uncalled genotypes
bcftools view -g ^miss -o rubra_pedigree_sniffles_FullGt.vcf rubra_pedigree_sniffles.vcf # 154,293

# remove variants with quality less than 20
bcftools view -i 'QUAL>=20' -o rubra_pedigree_sniffles_FullGt_HQ.vcf rubra_pedigree_sniffles_FullGt.vcf # 154,292

# remove SVs greater than 1 Mb, for deletions the logic is reversed
bcftools view -i 'INFO/SVLEN<=1000000 && INFO/SVLEN>=-1000000 || INFO/SVTYPE="BND"' rubra_pedigree_sniffles_FullGt_HQ.vcf > rubra_pedigree_sniffles_FullGt_HQ_LessThan1Mb.vcf #153783

# remove IMPRECISE variants
grep -v "IMPRECISE" rubra_pedigree_sniffles_FullGt_HQ_LessThan1Mb.vcf > rubra_pedigree_sniffles_FullGt_HQ_LessThan1Mb_PRECISE.vcf #131253

# remove hom alt in ref
bcftools view -e 'GT[4]="1/1"' -o rubra_pedigree_sniffles_FullGt_HQ_LessThan1Mb_PRECISE_NoAltHomRef.vcf rubra_pedigree_sniffles_FullGt_HQ_LessThan1Mb_PRECISE.vcf #128197

# mendelian inheritance
python filter_MI.py rubra_pedigree_sniffles_FullGt_HQ_LessThan1Mb_PRECISE_NoAltHomRef.vcf rubra_pedigree_sniffles_FullGt_HQ_LessThan1Mb_PRECISE_NoAltHomRef_MI.vcf #75615

# FINAL SVs - # 75,615

# by type
grep -v "#" rubra_pedigree_sniffles_FullGt_HQ_LessThan1Mb_PRECISE_NoAltHomRef_MI.vcf | cut -f 3 | grep -Eo '\.[A-Z]{3}\.' | sed 's/\.//g' | sort | uniq -c

   4208 BND
  34143 DEL
   2164 DUP
  34728 INS
    372 INV

# type and size of each SV
python density_plot_size.py rubra_pedigree_sniffles_FullGt_HQ_LessThan1Mb_PRECISE_NoAltHomRef_MI.vcf sniffles_size_data.tsv

# sv stats by length groups
```

### 5. CuteSV2 and SURVIVOR

Base directory - `/pickett_flora/projects/quercus_rubra/analyses_SV/5_cuteSV`

Commands used for SM1 (Nanopore) -
```bash
# run command
conda activate cutesv #v2.1.1
cuteSV \
	--max_cluster_bias_INS 100 \
	--diff_ratio_merging_INS 0.3 \
	--max_cluster_bias_DEL 100 \
	--diff_ratio_merging_DEL 0.3 \
	--max_size 10000000 \
	--genotype \
	--threads 10 \
	--sample SM1 \
	SM1_sorted.bam Qrubra_687_v2.0_chrs.fa SM1_cutesv.vcf ./output/

# stats
conda activate bcftools
bcftools stats SM1_cutesv.vcf > SM1_cutesv.vcf.stats #109954

# remove uncalled genotype variants
bcftools view -g ^miss -o SM1_cutesv_FullGt.vcf SM1_cutesv.vcf #109823

# remove low qual variants
bcftools view -i 'QUAL>=20' -o SM1_cutesv_FullGt_HQ.vcf SM1_cutesv_FullGt.vcf #94249

# remove IMPRECISE variants
grep -v "IMPRECISE" SM1_cutesv_FullGt_HQ.vcf > SM1_cutesv_FullGt_HQ_PRECISE.vcf #94249
```

Merge using SURVIVOR -
```bash
# create text file with vcf file names
ls SM1_cutesv_FullGt.vcf > sample_files
ls SM2_cutesv_FullGt.vcf >> sample_files
ls SM1316_cutesv_FullGt.vcf >> sample_files
ls SM1370_cutesv_FullGt.vcf >> sample_files
ls REF_cutesv_FullGt.vcf >> sample_files
 
# merge
/pickett_flora/software/SURVIVOR/Debug/SURVIVOR merge sample_files 100 1 1 0 0 30 cutesv_merged_100bp.vcf 

# stats
bcftools stats cutesv_merged_100bp.vcf > cutesv_merged_100bp.vcf.stats #206342

# since, we merged the full genotype individual vcf files, the SVs which are ./. are potentially 0/0 so let's do that
sed 's|\./\.|0/0|g' cutesv_merged_100bp.vcf > cutesv_merged_100bp_FullGt.vcf #206342

# remove low qual variants
bcftools view -i 'QUAL>=20' -o cutesv_merged_100bp_FullGt_HQ.vcf cutesv_merged_100bp_FullGt.vcf #174102

# remove variants longer than 1 Mb
bcftools view -i 'INFO/SVLEN<=1000000 && INFO/SVLEN>=-1000000 || INFO/SVTYPE="BND"' cutesv_merged_100bp_FullGt_HQ.vcf > cutesv_merged_100bp_FullGt_HQ_LessThan1Mb.vcf #173955

# double checked and all IMPRECISE variants are filtered out already

# remove hom alt in ref
bcftools view -e 'GT[4]="1/1"' -o cutesv_merged_100bp_FullGt_HQ_LessThan1Mb_NoAltHomRef.vcf cutesv_merged_100bp_FullGt_HQ_LessThan1Mb.vcf #171642

# Mendelian inheritance filter
python filter_MI.py cutesv_merged_100bp_FullGt_HQ_LessThan1Mb_NoAltHomRef.vcf merged_100bp_FullGt_HQ_LessThan1Mb_NoAltHomRef_MI.vcf

# FINAL - 99585

# sort vcf file, number of SVs are same
bcftools sort -o cutesv_merged_100bp_FullGt_HQ_LessThan1Mb_NoAltHomRef_MI_sorted.vcf cutesv_merged_100bp_FullGt_HQ_LessThan1Mb_NoAltHomRef_MI.vcf

# by type
grep -v "#" cutesv_merged_100bp_FullGt_HQ_LessThan1Mb_NoAltHomRef_MI_sorted.vcf | cut -f 3 | grep -Eo '\.[A-Z]{3}\.' | sed 's/\.//g' | sort | uniq -c

   2274 BND
  50702 DEL
   2240 DUP
  44108 INS
    261 INV

# size distribution
python density_plot_size.py cutesv_merged_100bp_FullGt_HQ_LessThan1Mb_NoAltHomRef_MI_sorted.vcf cutesv_size_data.tsv 

# sv stats by length groups
python cutesv_length_stats.py cutesv_merged_100bp_FullGt_HQ_LessThan1Mb_NoAltHomRef_MI_sorted.vcf cutesv_length_stats.tsv
```


### 6. SVIM

Base directory - `/pickett_flora/projects/quercus_rubra/analyses_SV/6_svim`

Commands used -
```bash
# run svim
conda activate svim #v2.0.0

svim alignment --min_sv_size 30 --max_sv_size 10000000 --sample SM1 ./output/ SM1_sorted.bam Qrubra_687_v2.0_chrs.fa

# rename
mv variants.vcf SM1_svim.vcf

# stats
conda activate bcftools
bcftools stats SM1_svim.vcf > SM1_svim.vcf.stats #553672
```

Merge using SURVIVOR -
```bash
# create text file with vcf file names
ls SM1_svim.vcf > sample_files
ls SM2_svim.vcf >> sample_files
ls SM1316_svim.vcf >> sample_files
ls SM1370_svim.vcf >> sample_files
ls REF_svim.vcf >> sample_files

# merge
/pickett_flora/software/SURVIVOR/Debug/SURVIVOR merge sample_files 100 1 1 1 0 30 svim_merged.vcf #2444210

# remove uncalled gt
bcftools view -g ^miss -o svim_merged_FullGt.vcf svim_merged.vcf #28427

# remove low qual variants
bcftools view -i 'QUAL>=20' -o svim_merged_FullGt_HQ.vcf svim_merged_FullGt.vcf #26536

# only keep PASS variants
grep -v "not_fully_covered" svim_merged_FullGt_HQ.vcf > svim_merged_FullGt_HQ_PASS.vcf #26536

# mendelian inheritance
python filter_SVs_pedigree_sense.py svim_merged_FullGt_HQ_PASS.vcf svim_merged_FullGt_HQ_PASS_MI.vcf #25,136
```

### 6. SURVIVOR

Base directory - `/pickett_flora/projects/quercus_rubra/analyses_SV/7_survivor_100bp`

Commands used - 
```bash
# list vcf files after MI filter
ls rubra_pedigree_sniffles_FullGt_HQ_PRECISE_NoAltHomRef_MI.vcf > sample_files
ls cutesv_merged_100bp_FullGt_HQ_NoHomAltRef_MI_sorted.vcf >> sample_files
ls svim_merged_100bp_FullGt_HQ_NoHomAltRef_MI_sorted.vcf >> sample_files

# merge if supported by at least 2 callers
/pickett_flora/software/SURVIVOR/Debug/SURVIVOR merge sample_files 100 2 1 0 0 30 sniffles_cutesv_svim_merged_C_2.vcf

# convert to 0 and 1 (sniffles, cuteSV, and SVIM)
perl -ne 'print "$1\n" if /SUPP_VEC=([^,;]+)/' sniffles_cutesv_svim_merged_C_2.vcf | sed -e 's/\(.\)/\1 /g' > sniffles_cutesv_svim_merged_C_2_overlap.txt 

# ---------------------

# merge if supported by at least 1 caller
/pickett_flora/software/SURVIVOR/Debug/SURVIVOR merge sample_files 100 1 1 0 0 30 sniffles_cutesv_svim_merged_C_1.vcf

# convert to 0 and 1
perl -ne 'print "$1\n" if /SUPP_VEC=([^,;]+)/' sniffles_cutesv_svim_merged_C_1.vcf | sed -e 's/\(.\)/\1 /g' > sniffles_cutesv_svim_merged_C_1_overlap.txt

# ---------------------
# Before MIER filter
# ---------------------

ls rubra_pedigree_sniffles_FullGt_HQ_PRECISE_NoAltHomRef.vcf > sample_files_before_MI
ls cutesv_merged_100bp_FullGt_HQ_NoHomAltRef.vcf >> sample_files_before_MI
ls svim_merged_100bp_FullGt_HQ_NoHomAltRef.vcf >> sample_files_before_MI 

# merge if supported by at least 1 caller
/pickett_flora/software/SURVIVOR/Debug/SURVIVOR merge sample_files_before_MI 100 1 1 0 0 30 sniffles_cutesv_svim_merged_beforeMI_C_1.vcf

# convert to 0 and 1
perl -ne 'print "$1\n" if /SUPP_VEC=([^,;]+)/' sniffles_cutesv_svim_merged_beforeMI_C_1.vcf | sed -e 's/\(.\)/\1 /g' > sniffles_cutesv_svim_merged_beforeMI_C_1_overlap.txt

# -----------------------
# before ANY filtering
# -----------------------

ls rubra_pedigree_sniffles_FullGt.vcf > sample_files_no_filter
ls cutesv_merged_100bp_FullGt.vcf >> sample_files_no_filter
ls svim_merged_100bp_FullGt.vcf >> sample_files_no_filter

# merge if supported by at least 1 caller
/pickett_flora/software/SURVIVOR/Debug/SURVIVOR merge sample_files_no_filter 100 1 1 0 0 30 sniffles_cutesv_svim_merged_NoFilter_C_1.vcf

# convert to 0 and 1
perl -ne 'print "$1\n" if /SUPP_VEC=([^,;]+)/' sniffles_cutesv_svim_merged_NoFilter_C_1.vcf | sed -e 's/\(.\)/\1 /g' > sniffles_cutesv_svim_merged_NoFilter_C_1_overlap.txt
```

### 7. Circos

Base directory - `/pickett_flora/projects/quercus_rubra/analyses_SV/8_circos`

Commands used -
```bash
# make sub directories
mkdir data etc plots

# change to data dir and keep all raw data here
# soft link consensus vcf file
ln -s ../../7_survivor_100bp/1_FINAL/sniffles_cutesv_svim_merged_C_2.vcf

# ----------------------
# INSERTIONS
# ----------------------
grep -v "^#" sniffles_cutesv_svim_merged_C_2.vcf | grep "INS" > insertions.tsv

# bed file
python extract_chr_start_end_INS.py insertions.tsv insertions.bed

# ---------------------
# DELETIONS
# ---------------------
grep -v "^#" sniffles_cutesv_svim_merged_C_2.vcf | grep "DEL" > deletions.tsv

# bed file
python extract_chr_start_end.py deletions.tsv deletions.bed

# --------------------------------
# Breakends (They are present in pairs. So, for each breakend there are two breakpoints associated. The two breakpoints at either end are called mates.
# --------------------------------

grep -v "^#" sniffles_cutesv_svim_merged_C_2.vcf | grep "BND" > breakends.tsv

# bed file
python bnd_chr_start_end.py breakends.tsv breakends.bed

# -----------------------
# DUPLICATIONS
# -----------------------

grep -v "^#" sniffles_cutesv_svim_merged_C_2.vcf | grep "DUP" > duplications.tsv 

# bed file
python extract_chr_start_end.py duplications.tsv duplications.bed

# -----------------------
# INVERSIONS
# -----------------------

grep -v "^#" sniffles_cutesv_svim_merged_C_2.vcf | grep "INV" > inversions.tsv

# bed file
python extract_chr_start_end_INV.py inversions.tsv inversions.bed

# to run circos
conda activate circos
circos -conf circos.conf
```

`circos.conf` - 
```bash
# circos.conf

luminance = 100
chroma = 70
chromosomes_units = 1000000

# RGB/HSV color definitions, color lists, location of fonts, fill patterns.
# Included from Circos distribution.
<<include etc/colors_fonts_patterns.conf>>

<colors>
Chr1* = blue
Chr2* = red
Chr3* = green
Chr4* = orange
Chr5* = purple
Chr6* = lgreen
Chr7* = grey
Chr8* = dblue
Chr9* = dred
Chr10* = dgreen
Chr11* = dorange
Chr12* = dpurple
</colors>

karyotype = ./data/karyotype_q_rubra_chromosomes.txt

<ideogram>

<spacing>
default = 0.005r

# make room for legend
<pairwise Chr12 Chr1>

spacing = 12r

</pairwise>

</spacing>

radius    = 0.9r
thickness = 20p
fill      = yes

<<include ideogram.label.conf>>

</ideogram>

################################################################
# The remaining content is standard and required. It is imported 
# from default files in the Circos distribution.
#
# These should be present in every Circos configuration file and
# overridden as required. To see the content of these files, 
# look in etc/ in the Circos distribution.

<image>
# Included from Circos distribution.

# override angle_offset defined in etc/image.conf
angle_offset* = -80.5
<<include etc/image.conf>>
</image>

# Debugging, I/O an dother system parameters
# Included from Circos distribution.
<<include etc/housekeeping.conf>>

# ticks
<<include ./ticks.conf>>

# ----------------------------
# TRACKS START HERE
# ----------------------------
<plots>

# ----------------------------
# GENES HEATMAP
# ----------------------------

<plot>
type    = heatmap
file    = data/genes_density.txt
# color list
color   = f7fbff, deebf7, c6dbef, 9ecae1, 6baed6, 4292c6, 2171b5, 08519c, 08306b # 9-class blues
r0      = 0.93r
r1      = 0.98r
# this increases color dynamic range for smaller values
scale_log_base = 0.5
min     = 0
max     = 100
</plot>

# ----------------------------
# REPEAT HEATMAP
# ----------------------------

<plot>
type    = heatmap
file    = data/repeats_density.txt
# color list
color   = f7fcf5, e5f5e0, c7e9c0, a1d99b, 74c476, 41ab5d, 238b45, 006d2c, 00441b # 9-class greens
r0      = 0.86r
r1      = 0.91r
# this increases color dynamic range for smaller values
scale_log_base = 0.5
min = 100
max = 3500
</plot>


# -------------------------
# INSERTIONS LINE PLOT
# -------------------------

<plot>

type      = line
thickness = 2

show = yes
file    = data/insertions_density.txt
color   = 1b9e77 #dark green
min     = 0
max     = 200
r0      = 0.79r
r1      = 0.84r

fill_color = 1b9e77

<backgrounds>
<background>
color     = vvlgreen
y0        = 0.006
</background>
<background>
color     = vvlred
y1        = 0.002
</background>
</backgrounds>

<axes>
<axis>
color     = lgrey_a2
thickness = 1
spacing   = 0.025r
</axis>
</axes>

</plot>

# -----------------------------
# DELETIONS LINE PLOT
# -----------------------------

<plot>

type      = line
thickness = 2

show = yes
file    = data/deletions_density.txt
color   = d95f02 #dark brown
min     = 0
max     = 200
r0      = 0.72r
r1      = 0.77r

fill_color = d95f02

<axes>
<axis>
color     = lgrey_a2
thickness = 1
spacing   = 0.025r
</axis>
</axes>

</plot>

# -----------------------------
# DUPLICATIONS LINE PLOT
# -----------------------------

<plot>

type      = line
thickness = 2

show = yes
file    = data/duplications_density.txt
color   = 7570b3 #purple
min     = 0
max     = 20
r0      = 0.65r
r1      = 0.70r

fill_color = 7570b3

<axes>
<axis>
color     = lgrey_a2
thickness = 1
spacing   = 0.025r
</axis>
</axes>

</plot>

# -----------------------------
# INVERSIONS LINE PLOT
# -----------------------------

<plot>

type      = line
thickness = 2

show = yes
file    = data/inversions_density.txt
color   = e7298a #pink
min     = 0
max     = 12
r0      = 0.58r
r1      = 0.63r

fill_color = e7298a

<axes>
<axis>
color     = lgrey_a2
thickness = 1
spacing   = 0.025r
</axis>
</axes>

</plot>

# ----------------------------
# SV HOTSPOT
# ----------------------------

#<plot>
#
#type            = tile
#layers_overflow = collapse
#
#file        = data/sv_hotspot_density.txt
#r0          = 0.49r
#r1          = 0.58r
#orientation = center
#
#layers      = 1
#margin      = 0.02u
#thickness   = 50
#padding     = 8
#
#stroke_thickness = 0.01
#stroke_color     = white
#
#color = black
#
#</plot>

# -------------------------
# BREAKEND ARROWS
# -------------------------

##<plot>
##
##type  = scatter
##file  = breakends_linkends.txt
##
##glyph      = triangle
##glyph_size = 24p
##
##min = 0
##max = 1
##r0  = 0.56r
##r1  = 0.56r
##
##fill_color = black
##
##<rules>
##
##<rule>
##condition  = 1
##fill_color = eval(lc "chr".substr(var(chr),2))
##</rule>
##
##</rules>
##
##</plot>
##
#</plots>

# -------------------------
# BREAKENDS LINKS
# -------------------------

<links>

<link>

file          = data/breakends_links.txt

color         = black
radius        = 0.49r
bezier_radius = 0.2r
thickness     = 1
#record_limit = 1000

<rules>
<rule>

condition = from(Chr1)
color = green
show = yes
flow = continue

</rule>

#<rule>

#condition = from(Chr2)
#show = yes
#flow = continue
#
#</rule>
#
#<rule>
#
#condition = from(Chr3)
#show = yes
#flow = continue 
#
#</rule>
#
#<rule>
#
#condition = from(Chr4)
#show = yes
#flow = continue 
#
#</rule>
#
#<rule>
#
#condition = from(Chr5)
#show = yes
#flow = continue 
#
#</rule>
#
#<rule>
#
#condition = from(Chr6)
#show = yes
#flow = continue 
#
#</rule>
#
#<rule>
#
#condition = from(Chr7)
#show = yes
#flow = continue 
#
#</rule>
#
#<rule>
#
#condition = from(Chr8)
#show = yes
#flow = continue 
#
#</rule>
#
#<rule>
#
#condition = from(Chr9)
#show = yes
#flow = continue 
#
#</rule>
#
#<rule>
#
#condition = from(Chr10)
#show = yes
#flow = continue 
#
#</rule>
#
#<rule>
#
#condition = from(Chr11)
#show = yes
#flow = continue 
#
#</rule>
#
#<rule>
#
#condition = from(Chr12)
#show = yes
#flow = continue 
#
#</rule>
#
#<rule>
#
#condition = to(Chr1)
#color = blue
#flow = continue 
#
#</rule>
#
#<rule>
#
#condition = to(Chr2)
#color = blue
#flow = continue
#
#</rule>
#
#<rule>
#
#condition = to(Chr3)
#color = green
#flow = continue
#
#</rule>
#
#<rule>
#
#condition = to(Chr4)
#color = orange
#flow = continue
#
#</rule>
#
#<rule>
#
#condition = to(Chr5)
#color = purple
#flow = continue
#
#</rule>
#
#<rule>
#
#condition = to(Chr6)
#color = lgreen
#flow = continue
#
#</rule>
#
#<rule>
#
#condition = to(Chr7)
#color = grey
#flow = continue
#
#</rule>
#
#<rule>
#
#condition = to(Chr8)
#color = dblue
#flow = continue
#
#</rule>
#
#<rule>
#
#condition = to(Chr9)
#color = dred
#flow = continue
#
#</rule>
#
#<rule>
#
#condition = to(Chr10)
#color = dgreen
#flow = continue
#
#</rule>
#
#<rule>
#
#condition = to(Chr11)
#color = dorange
#flow = continue
#
#</rule>
#
#<rule>
#
#condition = to(Chr12)
#color = dpurple
#flow = continue
#
#</rule>
#
##<rule>
##
##condition = 1
##thickness = 2
##z = 10
##flow = continue
#
##</rule>
#
</rules>

</link>

</links>

</plots>
```

### 8. Truvari

Base directory - `/pickett_flora/projects/quercus_rubra/analyses_SV/9_truvari`

Commands used for sniffles vcf file - 
```bash
# copy the consensus vcf file and all sniffles vcf file
cp ../../4_sniffles/rubra_pedigree_sniffles_FullGt_HQ_LessThan1Mb_PRECISE_NoAltHomRef_MI.vcf .
cp ../../4_sniffles/*vcf .

# bgzip and index
conda activate tabix
bgzip *vcf
for i in *gz; do; tabix $i; done

# run truvari v4.3.0
conda activate truvari
bash truvari.sh

# right now truvari does the comparisons but does not produce the summary.json file. I have created a github issue, let's see what happens
```

`truvari.sh` - 
```bash
for i in r*gz
do
	step=$(basename $i | sed 's/\.vcf\.gz//')
	echo $step

	truvari bench --sizemin 30 --sizefilt 30 --sizemax 1000000 --refdist 100 -b sniffles_cutesv_svim_merged_C_2_sorted.vcf.gz -c $i -o ./${step}_results
done
```

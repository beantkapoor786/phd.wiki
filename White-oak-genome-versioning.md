## Version 1
### Version 1.0.0
* HiFi PacBio reads filtered down to minimum passes = 4. Created using HiCanu.
* Base directory - `/pickett/projects/white_oak/version_1/1.0.0`
* Primary contig file - `/pickett/projects/white_oak/version_1/1.0.0/final_files/q_alba_v1.0.0.fasta`

### Version 1.1.0
* Removed haplotypic duplications with purge dups
* Base directory - `/pickett/projects/white_oak/version_1/1.1.0`
* Primary contig file - `/pickett/projects/white_oak/version_1/1.1.0/final_files/q_alba_v1.1.0.fasta`

## Version 2
### Version 2.0.0
* Found chloroplast contamination in version 1.0 assembly. Mapped pacbio hifi reads to pedunculate oak (Quercus robur) chloroplast genome. Filtered out reads which mapped 90% or more. Redid assembly using filtered reads with Hifiasm (Kmer = 47).
* Base directory - `/pickett/projects/white_oak/version_2/2.0.0`
* Primary contig file - `/pickett/projects/white_oak/version_2/2.0.0/final_files/q_alba_v2.0.0.fasta`

### Version 2.1.0
* Removed haplotypic duplications with purge dups
* Base directory - `/pickett/projects/white_oak/version_2/2.1.0`
* Primary contig file - `/pickett/projects/white_oak/version_2/2.1.0/final_files/q_alba_v2.1.0.fasta`

### Version 2.2.0
* Mapped version 2.1.0 genome to pedunculate oak chloroplast genome. Found 2 major contigs mapping almost completely to pedunculate oak cp genome. Kept those 2 contigs into a separate file.
* Base directory - `/pickett/projects/white_oak/version_2/2.2.0`
* Primary contig file - `/pickett/projects/white_oak/version_2/2.2.0/final_files/q_alba_v2.2.0.fasta`

### Version 2.3.0
* Separated out 28 largest pseudomolecules from ver. 2.2.0 for further analyses.
* Base directory - `/pickett/projects/white_oak/version_2/2.3.0`
* Primary contig file - `/pickett/projects/white_oak/version_2/2.3.0/final_files/q_alba_v2.3.0.fasta`

### Version 2.4.0
* Building from `v.2.3.0`. Scaffolded contigs into pseudochromosomes using 177 marker information.
* Base directory - `/pickett/projects/white_oak/version_2/2.4.0`
* Primary contig file - `/pickett/projects/white_oak/version_2/2.4.0/final_files/q_alba_v2.4.0.fasta`

## Version 3
### Version 3.0.0
* Found that most updated version of Hifiasm introduced Hi-C integration. With the introduction Hi-C data, Hifiasm produces primary and alternate haplotype draft genome files which are partially phased. Redid assembly using filtered PacBio CCS reads (removed cp reads) and HiC round 2 data with Hifiasm v.0.15.4 (Kmer = 47).
* Location of filtered PacBio CCS reads - `/pickett_flora/projects/white_oak/version_3/3.0.0/input_files`
* Location of HiC data round 2 - `/pickett_flora/projects/white_oak/raw_data/HiC_run2`
* Base directory - `/pickett_flora/projects/white_oak/version_3/3.0.0/analyses/1_hifiasm_run1`
* Primary haplotype file - `/pickett_flora/projects/white_oak/version_3/3.0.0/final_files/q_alba_v3.0.0.fasta`
* Alternate haplotype file - `/pickett_flora/projects/white_oak/version_3/3.0.0/final_files/q_alba_v3.0.0_alt_hap.fasta`

### Version 3.1.0
* Used purge_dups v.1.2.5 to remove any haplotypic duplication
* Primary haplotype base directory - `/pickett_flora/projects/white_oak/version_3/3.1.0/analyses/1_purge_dups_main`
* Primary haplotype file - `/pickett_flora/projects/white_oak/version_3/3.1.0/final_files/q_alba_v3.1.0.fasta`
* Alternate haplotype base directory - `/pickett_flora/projects/white_oak/version_3/3.1.0/analyses/2_purge_dups_alt_hap`
* Alternate haplotype file - `/pickett_flora/projects/white_oak/version_3/3.1.0/final_files/q_alba_v3.1.0_alt_hap.fasta`

### Version 3.2.0
* Mapped version 3.1.0 genome to quercus dentata chloroplast genome. Found 3 major contigs mapping completely to pedunculate oak cp genome. Kept those 3 contigs into a separate file.
* Primary haplotype base directory - `/pickett_flora/projects/white_oak/version_3/3.2.0/analyses/2_extract_cp_conitgs_from_purged_main_genome`
* Primary haplotype file - `/pickett_flora/projects/white_oak/version_3/3.2.0/final_files/q_alba_v3.2.0.fasta`
* Alternate haplotype base directory - `/pickett_flora/projects/white_oak/version_3/3.2.0/analyses/4_extract_cp_contigs_from_purged_alt_hap`
* Alternate haplotype file - `/pickett_flora/projects/white_oak/version_3/3.2.0/final_files/q_alba_v3.2.0_alt_hap.fasta`

### Version 3.3.0
* Took version 3.2.0, ran Juicer and 3d-dna to obtain chromosome scale primary and alternate haplotype assembly
* Primary haplotype base directory - `/pickett_flora/projects/white_oak/version_3/3.3.0/analyses/3_3d_dna_run2`
* Primary haplotype file - `/pickett_flora/projects/white_oak/version_3/3.3.0/final_files/q_alba_v3.3.0_hapA.fasta`
* Alternate haplotype base directory - `/pickett_flora/projects/white_oak/version_3/3.3.0/analyses/7_3d_dna_alt_hap_run1`
* Alternate haplotype file - `/pickett_flora/projects/white_oak/version_3/3.3.0/final_files/q_alba_v3.3.0_hapB.fasta`  
**NOTE** - Names and orientation of chromosomes match to that of _Quercus robur_ and _Q. lobata_. Both haplotype files are sorted first by chromosome number and then by length of scaffolds.
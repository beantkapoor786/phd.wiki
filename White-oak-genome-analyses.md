
## 1. Downloading sequence data to Staton Server

First, we needed to download pacbio data from novogene. lftp ended up being the solution:
```
lftp -u username --password pword ftp://usftp1.novogene.com
```
To recursively copy all files to local directory
```
mirror
```
## 2. Assembling Round 1 (April) and Round 2 (Sept) PacBio data
Now, We have two rounds of sequence data. One from April 2020 and another from Sep 2020. They both are placed in their own respective directories. Both of them contain PacBio HiFi reads which are really long and accurate reads. We have already run FastQC and MultiQC and the quality looks fantastic -

* April - Round 1 - `/staton/projects/white_oak/raw_data/pacbio/round1_Apr2020`
* Sep - Round 2 - `/staton/projects/white_oak/raw_data/pacbio/round2_Sep2020`

We are using HiCanu to assemble the white oak genome. It is a software specially designed for HiFi reads. It is already installed on the Staton server and it is a good idea to add its `PATH` to your `.bash_profile` file which is in your home directory. Once you have that done you can just use `canu` command to run HiCanu without worrying about its location.

Base directory - `/staton/projects/white_oak/analyses_round1and2/2_hicanu_assembly_20200909`

First of all, load minimap2 through spack -
```bash
spack load minimap2
```

Since we have two sets of data we will create symbolic links for both of them in our base directory using following commands -
```
ln -s ../../raw_data/pacbio/round1_Apr2020/PBmixSequel800_2_B01_PBZE_30hours_19kbV2PD_70pM_QuercusalbaMM1.fastq .
ln -s ../../raw_data/pacbio/round2_Sept2020/PBmixSequel863_1_A01_PCDH_30hours_20kbV2PD_70pM_QuercusalbaMM1_CCS/m54262U_200827_1927_192912.fastq .
```

Now we are all set to run canu assembler on our data. Since this is supposed to run for a long period of time, about 2 to 3 days, we can use `screen` command to do this. This is a really cool feature on LINUX which lets you run the commands even if you log out from the terminal - 
So type -
```
screen -S canu
```
This will open up another shell and now type the following command -
```bash
canu \
        -p WO_PB45X \
        genomeSize=766m \
        -pacbio-hifi *fastq \
        useGrid=false \
        maxMemory=450g \
        maxThreads=25 \
        >& out.txt
```
When you have successfully run this command you can come out of the screen by typing `Ctrl+A` `Ctrl+D`. Now if you type `screen -r canu` you will be in the same screen where canu command is running.

The above command finished in 2.5 days and the assembly turned out to be pretty good. Here are some stats -
```
The file is WO_PB45X.contigs.fasta
The number of contigs is 3838
The total length of the contigs is 1674063549
The average length of the contigs is 436181.226941115
The largest contig is 42320644
The smallest contig is 9021
The number of Ns is 0
N50: 6666570
L50: 71
N90: 758417
L90: 312
```

Now we need to do further analyses on this genome file.

**NOTE** - We decided to subset our pacbio to passes = 4 with the rationale that we will lose some coverage but will retain high quality sequence data. I made a short script to do that which resides in 
```
/staton/projects/white_oak/scripts
```
Then I used this data to assemble the White Oak genome and turns out this is a little bit better from the raw sequence data assembly. Therefore, we decided to use this assembly further down the line. The assembly file is named `WO_4_or_more_passes.contigs.fasta` and resides in this folder -
```
/staton/projects/white_oak/analyses_both_1_and_2/11_hicanu_4_or_more_passes_20200925
```
Here are the stats -
```
The file is WO_4_or_more_passes.contigs.fasta
The number of contigs is 3739
The total length of the contigs is 1670515131
The average length of the contigs is 446781.259962557
The largest contig is 39031969
The smallest contig is 9021
The number of Ns is 0
N50: 6607734
L50: 69
N90: 784316
L90: 309
```

## 2. Running BUSCO v.4.1.3

Base directory - `/staton/projects/white_oak/analyses_both_1_and_2/3_BUSCOv4_canu_assembly_20200913`

Busco stands for Benchmarking Universal Single Copy Orthologs. It attempts to provide a quantitative assessment of the completeness in terms of expected gene content of a genome assembly, transcriptome, or annotated gene set. We are using `BUSCO 4.1.3` which has already been installed on the Staton server. I have followed this [page](https://github.com/mestato/statonlabprivate/wiki/BUSCO-4.0.5-install) to load the Busco on my environment. First of all add these paths - 
```bash
export PATH=$PATH:/staton/software/Augustus_3.3.3/bin/
export PATH=$PATH:/staton/software/Augustus_3.3.3/scripts/
export PATH=$PATH:/staton/software/ncbi-blast-2.10.1+/bin/
export PATH=$PATH:/staton/software/sepp/
export AUGUSTUS_CONFIG_PATH="/staton/software/Augustus_3.3.3/config"
```
After adding all the above `PATH` to `~/.bashrc` file run the following commands-
```bash
source ~/.bashrc
spack load py-biopython
spack load prodigal
spack load /26vyowp
spack load kqulsun python@3.7.4%gcc@8.3.1+bz2+ctypes+dbm+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tix~tkinter~ucs4~uuid+zlib arch=linux-rhel8-ivybridge
spack load py-numpy
```
Then go to `/staton/software/busco` and run - 
```bash
python ./scripts/busco_configurator.py config/config.ini config/beant_config.ini
export BUSCO_CONFIG_FILE="/staton/software/busco/config/beant_config.ini"
```
We are all ready now to run Busco - 
```bash
busco -i ../2_hicanu_assembly_20200909/WO_PB45X.contigs.fasta -l embryophyta_odb10 -m genome -o busco_results_WO_PB45X --config /staton/software/busco/config/beant_config.ini
```
Run the above command in `screen` mode if you have other things to do on terminal.

So, we got the results and they were far from what was expected. The genome file we have contains 1.6 Gbp which is a little more than double the size of estimated genome size of white oak. Therefore, one would expect to have a huge proportion of duplicated genes but that wasn't the case here.

```
# BUSCO version is: 4.1.3 
# The lineage dataset is: embryophyta_odb10 (Creation date: 2020-08-05, number of species: 50, number of BUSCOs: 1614)
# Summarized benchmarking in BUSCO notation for file /staton/projects/white_oak/analyses_round1and2/2_hicanu_assembly_20200909/WO_PB45X.contigs.fasta
# BUSCO was run in mode: genome

	***** Results: *****

	C:73.1%[S:72.4%,D:0.7%],F:14.1%,M:12.8%,n:1614	   
	1181	Complete BUSCOs (C)			   
	1169	Complete and single-copy BUSCOs (S)	   
	12	Complete and duplicated BUSCOs (D)	   
	227	Fragmented BUSCOs (F)			   
	206	Missing BUSCOs (M)			   
	1614	Total BUSCO groups searched
```

So, to interpret this result, we have 73% complete orthologs which is not bad for this draft genome file. However we have 0.7% duplicated genes which makes us think how is this possible. Then, I ran this version of Busco on Jiali's blueberry genome file and got completely different results from what she got. That made us think that we should run v3 of Busco and see what we will get. We have got to solve this mystery!

## 3. Running Busco v.3

Base directory - `/staton/projects/white_oak/analyses_both_1_and_2/8_BUSCOv3_canu_assembly_20200922`

It was a complete mess to run Busco v3 because of the permissions and everything. However, I think I got it now and I don't want to figure it out again. So here I am. Most of the documentation comes from [this](https://vcru.wisc.edu/simonlab/bioinformatics/programs/busco/BUSCO_v3_userguide.pdf) and [this](https://busco-archive.ezlab.org/v3/) page. First of all you need to download a version of busco using the following command - 
```bash
wget https://gitlab.com/ezlab/busco/-/archive/3.0.2/busco-3.0.2.zip
unzip busco-3.0.2.zip
cd busco-3.0.2
python setup.py install --user
```

After this you have to copy the augustus folder to your own base folder so that you can ACCESS it. I used the following command - 
```bash
cp -r /staton/spack/opt/spack/linux-rhel8-ivybridge/gcc-9.2.0/augustus-3.3.2-bcoad7sjh2dkqokzygkavu565urwlsix/ .
```
Go to `busco-3.0.2/config/` and run the following command - 
```bash
cp config.ini.default config.ini
```
After this you have to edit the paths of various dependencies (tblastn, makeblastdb, augustus, hmmer) of the `config.ini` file. Mine looks like this -
```bash
[tblastn]
# path to tblastn
path = /staton/software/ncbi-blast-2.10.1+/bin/

[makeblastdb]
# path to makeblastdb
path = /staton/software/ncbi-blast-2.10.1+/bin/

[augustus]
# path to augustus
path = /staton/projects/white_oak/analyses_both_1_and_2/8_BUSCOv3_canu_assembly_20200922/augustus-3.3.2-bcoad7sjh2dkqokzygkavu565urwlsix/bin

[etraining]
# path to augustus etraining
path = /staton/projects/white_oak/analyses_both_1_and_2/8_BUSCOv3_canu_assembly_20200922/augustus-3.3.2-bcoad7sjh2dkqokzygkavu565urwlsix/bin

# path to augustus perl scripts, redeclare it for each new script
[gff2gbSmallDNA.pl]
path = /staton/projects/white_oak/analyses_both_1_and_2/8_BUSCOv3_canu_assembly_20200922/augustus-3.3.2-bcoad7sjh2dkqokzygkavu565urwlsix/scripts
[new_species.pl]
path = /staton/projects/white_oak/analyses_both_1_and_2/8_BUSCOv3_canu_assembly_20200922/augustus-3.3.2-bcoad7sjh2dkqokzygkavu565urwlsix/scripts
[optimize_augustus.pl]
path = /staton/projects/white_oak/analyses_both_1_and_2/8_BUSCOv3_canu_assembly_20200922/augustus-3.3.2-bcoad7sjh2dkqokzygkavu565urwlsix/scripts

[hmmsearch]
# path to HMMsearch executable
path = /staton/spack/opt/spack/linux-rhel8-ivybridge/gcc-9.2.0/hmmer-3.3-26vyowpu3rlqw7s3fkrbvoxm2cpmibye/bin/

[Rscript]
# path to Rscript, if you wish to use the plot tool
path = /usr/bin/
```

One of the ways to figure out these paths is - open a new terminal and type in each path and check if these exact paths exist on your system. They may vary a little bit and you have to take care of that.

Now you have to download the lineage dataset. I used `embryophyta_odb10` - 
```bash
wget https://busco-archive.ezlab.org/v3/datasets/prerelease/embryophyta_odb10.tar.gz
tar -xzf embryophyta_odb10.tar.gz
```
Then run the following commands. **NOTE** change these according to your filesystem -
```bash
spack load augustus
export AUGUSTUS_CONFIG_PATH="/staton/projects/white_oak/analyses_both_1_and_2/8_BUSCOv3_canu_assembly_20200922/augustus3.3.2bcoad7sjh2dkqokzygkavu565urwlsix/config"
export BUSCO_CONFIG_FILE="/staton/projects/white_oak/analyses_both_1_and_2/8_BUSCOv3_canu_assembly_20200922/busco-3.0.2/config/config.ini"
```

Now, you should be all set to run Busco v3 (Hopefully!). Run it on `screen` by being in the `busco-3.0.2` directory - 
```bash
python scripts/run_BUSCO.py -i ../../2_hicanu_assembly_20200909/WO_PB45X.contigs.fasta \
-m genome \
-o buscov3_results_WO_PB45X \
-l embryophyta_odb10 \ 
-c 15
```
Ahaa! Folks wait no more coz the results are here aannnddddd drum roles please, here they are -
```
# BUSCO version is: 3.0.1 
# The lineage dataset is: embryophyta_odb10 (Creation date: 2017-12-01, number of species: 60, number of BUSCOs: 1375)
# To reproduce this run: python /staton/spack/opt/spack/linux-rhel8-ivybridge/gcc-9.2.0/busco-3.0.1-5jqbeqejjtriphqtirjz6c5lqeelpjm7/bin/run_BUSCO.py -i ../../2_hicanu_assembly_20200909/WO_PB45X.contigs.fasta -o buscov3_results_WO_PB45X -l embryophyta_odb10/ -m genome -c 15 -sp arabidopsis
#
# Summarized benchmarking in BUSCO notation for file ../../2_hicanu_assembly_20200909/WO_PB45X.contigs.fasta
# BUSCO was run in mode: genome

        C:97.0%[S:8.4%,D:88.6%],F:0.4%,M:2.6%,n:1375

        1333    Complete BUSCOs (C)
        115     Complete and single-copy BUSCOs (S)
        1218    Complete and duplicated BUSCOs (D)
        6       Fragmented BUSCOs (F)
        36      Missing BUSCOs (M)
        1375    Total BUSCO groups searched
```
Hoo! We got it! Our hypothesis that busco v4 does something weird with the genome file has come to light! We need to have A TALK with the busco authors. Anywaaayyssss, so this result says that our genome is 97% complete and 88.6% duplicated - exactly what we expected. Haa - now I can live my life peacefully.

**NOTE** - I tried to reproduce this again and ran into the following error and could not figure out what's going on for an hour -
```
Traceback (most recent call last):
  File "scripts/run_BUSCO.py", line 212, in <module>
    main()
  File "scripts/run_BUSCO.py", line 150, in main
    config = BuscoConfig(config_file, _parse_args())
  File "scripts/run_BUSCO.py", line 44, in _parse_args
    'this distribution and the BUSCO user guide.' % BuscoConfig.VERSION,
AttributeError: type object 'BuscoConfig' has no attribute 'VERSION'
```
If you also face this error then this is likely due to the fact that version 4 is clashing with version 3. I ran `spack load busco` which loads busco v3.0.1 and it ran fine.

## 4. Purge dups
Next we move on to purge dups. So, now we have a haploid assembly which is 1.6 Gbp long and it shouldn't be the case, right? Because the haploid genome size of white oak is around 766 Mbp. This is because white oak is highly heterozygous. Therefore, when the assembler algorithms try to assemble the sequences into contigs, the allelic relationships between haplotypes become hard to identify, causing haplotigs to not only be mislabelled as primary contigs but also overlaps to be kept among primary contigs. Purge_dups tries to resolve the haplotigs and overlaps in a primary assembly, using both sequence similarity and read depth.

Base directory - `/staton/projects/white_oak/analyses_both_1_and_2/4_purge_dups_20200916`

Purge_dups has already been installed in `/staton/software` and therefore we can use that software for this analyses. First of all we will create a file which contains paths to the sequence files. Each file path should be in new line - 
```bash
echo "/staton/projects/white_oak/raw_data/pacbio/round1_Apr2020/PBmixSequel800_2_B01_PBZE_30hours_19kbV2PD_70pM_QuercusalbaMM1.fastq" >> pblist.txt
echo "/staton/projects/white_oak/raw_data/pacbio/round2_Sept2020/PBmixSequel863_1_A01_PCDH_30hours_20kbV2PD_70pM_QuercusalbaMM1_CCS/m54262U_200827_192912.fastq" >> pblist.txt
```
Then create a symbolic link of the genome file in this directory -
```bash
ln -s /staton/projects/white_oak/analyses_both_1_and_2/2_hicanu_assembly_20200909/WO_PB45X.contigs.fasta .
```
Use the following command to generate a configuration file- 
```bash
python /staton/software/purge_dups/scripts/pd_config.py \
./WO_PB45X.contigs.fasta \
pblist.txt
```
Then we have to get our environment set up - 
```bash
spack load minimap2
export PATH=$PATH:/staton/software/busco/bin
```
Now you should be good to run purge_dups -
```python
python /staton/software/purge_dups/scripts/run_purge_dups.py \ 
config.json \
/staton/software/purge_dups/bin/ \ 
WO -p bash \
>& out.txt
```
The above command ran successfully. I then used a perl script to find out some general stats for our purged assembly -
```
/staton/unpublished_lab_code/perl/fasta_scripts/avg_n50.pl WO_PB45X.contigs/seqs/WO_PB45X.contigs.purged.fa 
```
and here are the results -
```
The file is WO_PB45X.contigs/seqs/WO_PB45X.contigs.purged.fa
The number of contigs is 407
The total length of the contigs is 969304945
The average length of the contigs is 2381584.63144963
The largest contig is 42320644
The smallest contig is 19983
The number of Ns is 437
N50: 10615986
L50: 30
N90: 3014015
L50: 92
```
That's pretty good. We went down from 3838 contigs in our original assembly to 407 contigs. Total length of contigs reduced to 969 Mbp from 1.6 Gbp. The length of largest contig remained the same however the length of smallest contig increased from 9 Kbp to 19 Kbp. Now our N50 is 10.6 Mbp. Cheers!

**NOTE** - We used the passes = 4 assembly and applied the purge dups pipeline. The assembly is in -
```bash
/staton/projects/white_oak/analyses_both_1_and_2/16_purge_dups_automated_passes4_20201008/WO_4_or_more_passes.contigs/seqs
```
which is a little better than the original one. Here are the stats -
```
The file is WO_4_or_more_passes.purged.fa
The number of contigs is 394
The total length of the contigs is 949848188
The average length of the contigs is 2410782.20304569
The largest contig is 39031969
The smallest contig is 17889
The number of Ns is 713
N50: 12403177
L50: 27
N90: 3033356
L90: 86
```
Therefore, we will be using this haploid assembly from this point forward.
Here are the busco results for passes = 4 purged White Oak assembly -
```
# BUSCO version is: 3.0.1 
# The lineage dataset is: embryophyta_odb10 (Creation date: 2017-12-01, number of species: 60, number of BUSCOs: 1375)
# To reproduce this run: python scripts/run_BUSCO.py -i ../../16_purge_dups_automated_passes4_20201008/WO_4_or_more_passes.contigs/seqs/WO_4_or_more_passes.purged.fa -o results -l embryophyta_odb10/ -m genome -c 15 -sp arabidopsis
#
# Summarized benchmarking in BUSCO notation for file ../../16_purge_dups_automated_passes4_20201008/WO_4_or_more_passes.contigs/seqs/WO_4_or_more_passes.purged.fa
# BUSCO was run in mode: genome

	C:96.6%[S:75.9%,D:20.7%],F:0.4%,M:3.0%,n:1375

	1328	Complete BUSCOs (C)
	1043	Complete and single-copy BUSCOs (S)
	285	Complete and duplicated BUSCOs (D)
	6	Fragmented BUSCOs (F)
	41	Missing BUSCOs (M)
	1375	Total BUSCO groups searched
```

Record of the combination of different cutoffs tried - 
```
2 20 60
1 18 80
2 10 60
2 5 60
```

## 5. Extracting Chloroplast and Mitochondrial genome
Now, we have a good enough assembly that we can expect that the two of the contigs contain chloroplast and mitochondrial genome that needs to be taken out from the original assembly and put them in their own separate files. Chloroplast genome is highly conserved among plants and therefore we can map our genome file to one of the Quercus species and find out what region of which contig aligns to the chloroplast genome. **Fact** - Chloroplast genome is about 120 Kbp to 160 Kbp, something to keep in mind! Okay, we will use minimap2. First I download the chloroplast genome file of Q. robur from NCBI. Base directory for this analyses -
```bash
/staton/projects/white_oak/analyses_both_1_and_2/19_chloroplast_dna_20201017
```
Load minimap2 - 
```bash
spack load minimap2
```
Map the passes = 4 purged genome file to Q. robur chloroplast genome - 
```bash
minimap2 -ax map-pb quercus_robur_chloroplast/quercus_robur_chloroplast_genome.fasta WO_4_or_more_passes.purged.fa > aln.sam
```
Next, we need to sort and convert it to bam file - 
```bash
samtools sort -o aln.sorted.bam aln.sam
```
Inspect the sam file with the `less` command as it is a huge file
```bash
less aln.sam
```
We can see there is only one alignment (great news!) that is strangely the very first contig `>tig00000001` and is also the longest contig, around 39 Mbp and the size of the Q. robur chloroplast genome is 161,172 bp. The alignment starts from the position 9652 - I guess this is the white oak conitg position but I am not sure! Here is the top portion of sam file -
```
@SQ     SN:NC_046388.1  LN:161172
@PG     ID:minimap2     PN:minimap2     VN:2.14-r883    CL:minimap2 -ax map-pb quercus_robur_chloroplast/quercus_robur_chloroplast_genome.fasta WO_4_or_more_passes.purged.fa
tig00000001     0       NC_046388.1     9652    60      33562881S43M1I39M1I93M7I65M7I47M1I140M3D118M6D116M35D751M4D10M1D2343M1I59M1D511M2D45M9I92M6I109M1D10M4D395M3I167M4D350M1D26M6I303M5463214S      *       0       0       CGTTTTAGTTAAAAATAATACCGGAAAGAGGTTTTTAACTTTTGACTTTTTTTCCAAATTTTTTAGGAATTTTCATGCCTGGGTCGAGTATTAACGGAATTTGGGACTAAAATTTTGTTCTCGCTTTCTCAGCCTATCTCATACCGTTTTGGGTAAAACTAATGCCGAAAGGGGATTTTTAATTTTTTGAATTTTTTGCTATTTTTTTCGTGATTTATTGCCCGGTTCGAGTATGAACGGAATTCGTGACTAAAATTTTTTGCTCGCTTTCTCGGCCTATCTCACCCCGTTTTGGCTAAAAATAATTCTGGAAAGAGGTTTTTAATTTTTTGAATTTTTTTCCATTTTTTTTGAATTTTCTTGCCCGGGCTTAGAATGAACGAAATTAGGGACAAAATTTTTTTTATCTCTTTCTCAGCCTCCCTCAACCCGTTTTGGATAGAAATAATGCCGGAATTAACTTTTTTAATTGTTTGAATTTTTTTGCTTTTTTTTTTTTGGAATTTTCCAGCTCGGGTCGAGAATGAACGGAATTCGGGAC
```

## 6. Busco v.4.1.4 (stable release)
Go to this directory `/staton/software/BUSCO_4.1.4/busco` and run `python3 setup.py install --user`. This should install busco v.4.1.4 on your environment. Check it by using this command `busco --version`. Then I used the following commands to set up - 

```bash
export PATH=$PATH:/staton/software/Augustus_3.3.3/bin/
export PATH=$PATH:/staton/software/Augustus_3.3.3/scripts/
export PATH=$PATH:/staton/software/ncbi-blast-2.10.1+/bin/
export PATH=$PATH:/staton/software/sepp/
export AUGUSTUS_CONFIG_PATH="/staton/software/Augustus_3.3.3/config"
source ~/.bashrc
spack load py-biopython
spack load prodigal
spack load /26vyowp
spack load kqulsun python@3.7.4%gcc@8.3.1+bz2+ctypes+dbm+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tix~tkinter~ucs4~uuid+zlib arch=linux-rhel8-ivybridge
spack load py-numpy
export BUSCO_CONFIG_FILE="/staton/software/BUSCO_4.1.4/busco/config/my_config"
```
That's it! You are ready to run Busco v.4.1.4! I ran busco on my passes = 4 purged genome file using the following command -
```bash
busco -i ../16_purge_dups_automated_passes4_20201008/WO_4_or_more_passes.contigs/seqs/WO_4_or_more_passes.purged.fa \
-l embryophyta_odb10/ \
-m genome \
-o results \
--config /staton/software/BUSCO_4.1.4/busco/config/my_config.ini
```

**NOTE** - Okay, so after creating an awesome draft assembly, trying out all the different cutoff values for purge dups, we observed that our genome file 
is contaminated with chloroplast sequences. We blasted q. robur's cp genome to our genome file and more than 50 contigs had cp genomes seqs 
with an alignment length of > 10Kb. So, we decided that we should go back to the raw reads stage, map the raw reads to the cp genome, remove
any reads which mapped more than 90% to the genome, generate a new assembly with hifiasm and purge_dups. So, subsetting of reads has been done 
in these directories -
```bash
/pickett/projects/white_oak/analyses_both_1_and_2/52_subset_round1_reads_20200201
/pickett/projects/white_oak/analyses_both_1_and_2/53_subset_round2_reads_20210203
```

## 7. Hifiasm kmer = 47 (without cp reads)

Base directory - `/pickett/projects/white_oak/analyses_no_cp/1_hifiasm_kmer47_20210203`

Commands used - 
```bash
# soft link to fastq files from which cp reads have been removed
ln -s ../../raw_data/pacbio/round1_Apr2020/white_oak_pacbio_ccs_round1_WITHOUT_cp.fastq.gz .
ln -s ../../raw_data/pacbio/round2_Sept2020/PBmixSequel863_1_A01_PCDH_30hours_20kbV2PD_70pM_QuercusalbaMM1_CCS/white_oak_pacbio_ccs_round2_WITHOUT_cp.fastq.gz .

# run hifiasm
/pickett/software/hifiasm/hifiasm -o WO_passes4_kmer47_no_cp -t 20 -k 47 ./*fastq.gz
```
Assembly stats - 
```
The file is WO_passes4_kmer47_no_cp.p_ctg.fa
The number of contigs is 679
The total length of the contigs is 1033277356
The average length of the contigs is 1521763.41089838
The largest contig is 53162475
The smallest contig is 21699
The number of Ns is 0
N50: 24798506
L50: 15
N90: 6110018
L50: 45
```
Pretty good! Actually, this assembly is slightly better than the previous best assembly.
Busco scores - 
```
# BUSCO version is: 5.0.0 
# The lineage dataset is: embryophyta_odb10 (Creation date: 2020-09-10, number of species: 50, number of BUSCOs: 1614)
# Summarized benchmarking in BUSCO notation for file /pickett/projects/white_oak/analyses_no_cp/3_busco_hifiasm_20210203/WO_passes4_kmer47_no_cp.p_ctg.fa
# BUSCO was run in mode: genome
# Gene predictor used: metaeuk

	***** Results: *****

	C:97.9%[S:79.5%,D:18.4%],F:0.7%,M:1.4%,n:1614	   
	1580	Complete BUSCOs (C)			   
	1283	Complete and single-copy BUSCOs (S)	   
	297	Complete and duplicated BUSCOs (D)	   
	12	Fragmented BUSCOs (F)			   
	22	Missing BUSCOs (M)			   
	1614	Total BUSCO groups searched	
```

## 8. Purge_dups

Base directory - `/pickett/projects/white_oak/analyses_no_cp/2_purge_hifiasm_kmer47_20210203`
Commands used - 
```bash
echo "/pickett/projects/white_oak/raw_data/pacbio/round1_Apr2020/white_oak_pacbio_ccs_round1_WITHOUT_cp.fastq.gz" > pblist.txt
echo "/pickett/projects/white_oak/raw_data/pacbio/round2_Sept2020/PBmixSequel863_1_A01_PCDH_30hours_20kbV2PD_70pM_QuercusalbaMM1_CCS/white_oak_pacbio_ccs_round2_WITHOUT_cp.fastq.gz" >> pblist.txt

spack load minimap2
export PATH=$PATH:/pickett/software/busco/bin

/home/bkapoor/purge_dups-1.0.1/scripts/pd_config.py WO_passes4_kmer47_no_cp.p_ctg.fa pblist.txt 

nohup python /home/bkapoor/purge_dups-1.0.1/scripts/run_purge_dups.py config.json /home/bkapoor/purge_dups-1.0.1/bin/ WO -p bash &
```
Assembly stats - 
```
The file is WO_passes4_kmer47_no_cp.purged.fa
The number of contigs is 184
The total length of the contigs is 808996568
The average length of the contigs is 4396720.47826087
The largest contig is 53162475
The smallest contig is 15630
The number of Ns is 1610
N50: 27071532
L50: 11
N90: 10729397
L50: 28
```
Amazing numbers again! Busco scores - 
```
# BUSCO version is: 5.0.0 
# The lineage dataset is: embryophyta_odb10 (Creation date: 2020-09-10, number of species: 50, number of BUSCOs: 1614)
# Summarized benchmarking in BUSCO notation for file /pickett/projects/white_oak/analyses_no_cp/6_busco_purged_hifiasm_20210203/WO_passes4_kmer47_no_cp.purged.fa
# BUSCO was run in mode: genome
# Gene predictor used: metaeuk

	***** Results: *****

	C:97.5%[S:91.9%,D:5.6%],F:0.7%,M:1.8%,n:1614	   
	1575	Complete BUSCOs (C)			   
	1484	Complete and single-copy BUSCOs (S)	   
	91	Complete and duplicated BUSCOs (D)	   
	12	Fragmented BUSCOs (F)			   
	27	Missing BUSCOs (M)			   
	1614	Total BUSCO groups searched
```
Busco scores as expected. The real question was, is this assembly, free of cp reads, so we blasted this genome file to q. robur's cp genome
and found out that there are only two major contigs which map fully to the cp genome. Yaayyyy! Those two contigs were - `ptg000196l` and `ptg000104l`. So, we removed these two contigs and have the clean genome purged file as -
```bash
/pickett/projects/white_oak/analyses_no_cp/7_remove_cp_from_purged_20210205/WO_passes4_kmer47_purged_removed_cp.fa
```
Hopefully, this would be a great candidate for Juicer and 3d-dna pipeline once the HiC data arrives!

## 9. Hi-C data
We finally got the HiC data (02-19-2021) named `FastqFiles_NVS081B_Debolt.tar` for which we have been waiting for at least a month! So, it is a 51 Gb tar file which I cannot directly download on server so I decided to first download it on my own computer and then scp it to the server. Bad idea! My wifi is slow that it shows 50 hours on scping it to the server. I should go to the campus to do so!

## 10. Downloading RNAseq data to Flora server (03/08/2021)
Used this command to download data - 
```
wget -r -c ftp://X202SC19113560-Z01-F001:jxa3wtej@usftp21.novogene.com:21/
```
Some useful information about this port -
```
Address：usftp21.novogene.com
Port：21
User：X202SC19113560-Z01-F001
Password：jxa3wtej
```

## 11. Estimating genome size of white oak using GenoScope
Base directory - `/pickett/projects/white_oak/analyses_both_1_and_2/7_jellyfish_20200921`  
Commands used - 
```
# Usage: bash commands.sh

# Load jellyfish
spack load jellyfish

# Run jellyfish
jellyfish count -C -m 21 -s 30000000000 -t 15 *.fastq -o reads.jf

# histogram
jellyfish histo -t 15 reads.jf > reads.histo

# then scp the histo file to your local computer and then upload it to the genome scope website to get the final results
```
Here is the result - http://qb.cshl.edu/genomescope/analysis.php?code=sYLuy2gSKzCYPdz6BN77

From GenoScope, estimated genome size of white oak is 626 Mb which is way lower. Interestingly, Matt saw similar results for green ash.

## 12. HiC - Round 2
HiC data arrived on June 29, 2021. They have been downloaded here - 
`/pickett_flora/projects/white_oak/raw_data/HiC_run2`  
Commands used to download the data - 
```
wget --user=mstaton --password='THYLXMrWvR' http://lennon.gnets.ncsu.edu/Staton/staton_S1_L001_R1_001.fastq.gz
wget --user=mstaton --password='THYLXMrWvR' http://lennon.gnets.ncsu.edu/Staton/staton_S1_L001_R2_001.fastq.gz
```

## 13. More RNA seq data
Commands used to download data using `wget` - 
```
ftp://X202SC19113560-Z01-F002:9zp8kfn0@usftp21.novogene.com:21/checkSize.xls
ftp://X202SC19113560-Z01-F002:9zp8kfn0@usftp21.novogene.com:21/raw_data/Rawdata_Readme.pdf
ftp://X202SC19113560-Z01-F002:9zp8kfn0@usftp21.novogene.com:21/raw_data/wo1/MD5.txt
ftp://X202SC19113560-Z01-F002:9zp8kfn0@usftp21.novogene.com:21/raw_data/wo1/wo1_1.fq.gz
ftp://X202SC19113560-Z01-F002:9zp8kfn0@usftp21.novogene.com:21/raw_data/wo1/wo1_2.fq.gz
ftp://X202SC19113560-Z01-F002:9zp8kfn0@usftp21.novogene.com:21/raw_data/wo2/MD5.txt
ftp://X202SC19113560-Z01-F002:9zp8kfn0@usftp21.novogene.com:21/raw_data/wo2/wo2_1.fq.gz
ftp://X202SC19113560-Z01-F002:9zp8kfn0@usftp21.novogene.com:21/raw_data/wo2/wo2_2.fq.gz
ftp://X202SC19113560-Z01-F002:9zp8kfn0@usftp21.novogene.com:21/raw_data/wo3/MD5.txt
ftp://X202SC19113560-Z01-F002:9zp8kfn0@usftp21.novogene.com:21/raw_data/wo3/wo3_1.fq.gz
ftp://X202SC19113560-Z01-F002:9zp8kfn0@usftp21.novogene.com:21/raw_data/wo3/wo3_2.fq.gz
ftp://X202SC19113560-Z01-F002:9zp8kfn0@usftp21.novogene.com:21/raw_data/wo4/MD5.txt
ftp://X202SC19113560-Z01-F002:9zp8kfn0@usftp21.novogene.com:21/raw_data/wo4/wo4_1.fq.gz
ftp://X202SC19113560-Z01-F002:9zp8kfn0@usftp21.novogene.com:21/raw_data/wo4/wo4_2.fq.gz
ftp://X202SC19113560-Z01-F002:9zp8kfn0@usftp21.novogene.com:21/report/X202SC19113560-Z01-F002_final_20210617143847.zip
```

## 14. SyRI plot  
Base directory - `/pickett_flora/projects/white_oak/version_3/3.3.0/analyses/20_syri_hapA_to_hapB_3d_dna_output`  
Commands used -  
```bash
# load minimap2 and align genomes using SyRI specific flags
spack load minimap2
minimap2 -ax asm5 --eqx -t 20 q_alba_v3.3.0_chromosomes_corrected_names.fasta q_alba_v3.3.0_alt_hap_chrs_corrected_names.fasta > alba_A_to_B.sam

# convert sam to bam
spack load samtools@1.9
samtools view -b -@ 20 alba_A_to_B.sam > alba_A_to_B.bam

# activate and run syri - before running SyRI make sure you are using SyRI python version
spack unload python
conda activate syri
which python
python /home/bkapoor/syri-1.5/syri/bin/syri -c alba_A_to_B.bam -r q_alba_v3.3.0_chromosomes_corrected_names.fasta -q q_alba_v3.3.0_alt_hap_chrs_corrected_names.fasta -F B --cigar --nc 40

# generate plot
python /home/bkapoor/syri-1.5/syri/bin/plotsr syri.out q_alba_v3.3.0_chromosomes_corrected_names.fasta q_alba_v3.3.0_alt_hap_chrs_corrected_names.fasta -H 8 -W 5
```

## 15. Mapping PacBio reads to Hap B to produce coverage plot for Chr 04 deletion region
Base directory - `/pickett_flora/projects/white_oak/version_3/3.3.0/analyses/24_pbsv_hapB/1_mapping_pbmm2`  
Commands used - 
```bash
# Aug 04, 2021

conda activate pbmm2

# index genome
pbmm2 index --preset CCS q_alba_v3.3.0_hapB.fasta q_alba_v3.3.0_hapB.mmi

# align round 1 reads
pbmm2 align q_alba_v3.3.0_hapB.mmi white_oak_pacbio_ccs_round1_WITHOUT_cp.fastq.gz q_alba_v3.3.0_hapB_round1_sorted.bam --preset CCS --sort --rg '@RG\tID:id_round1\tSM:sample_round1' -j 20

# align round 2 reads
pbmm2 align q_alba_v3.3.0_hapB.mmi white_oak_pacbio_ccs_round2_WITHOUT_cp.fastq.gz q_alba_v3.3.0_hapB_round2_sorted.bam --preset CCS --sort --rg '@RG\tID:id_round2\tSM:sample_round2' -j 20

# merge bam files
samtools merge q_alba_v3.3.0_hapB_round1_sorted.bam q_alba_v3.3.0_hapB_round2_sorted.bam q_alba_v3.3.0_hapB_sorted.bam

# filter out 5 Mb - 20 Mb region of Chr 4 and filter out mappings with MAPQ < 20
samtools view -bq 20 q_alba_v3.3.0_hapB_sorted.bam "Qalba_HapB_Chr04:5000000-20000000" > q_alba_v3.3.0_hapB_sorted_Chr04_5Mb-20Mb_20MAPQ.bam

# generate depth stats file
samtools depth q_alba_v3.3.0_hapB_sorted_Chr04_5Mb-20Mb_20MAPQ.bam > q_alba_v3.3.0_hapB_sorted_Chr04_5Mb-20Mb_20MAPQ.bam.stats
```
Then, I took this file `q_alba_v3.3.0_hapB_sorted_Chr04_5Mb-20Mb_20MAPQ.bam.stats` and imported it into R to generate coverage plot. Here are the R codes - 
```R
# required libraries
library(ggplot2)

# read in the data frame
df <- read.table("q_alba_v3.3.0_hapB_sorted_Chr04_5Mb-25Mb_20MAPQ.bam.depth.stats", sep = "\t")

# subset dataframe to generate coverage plot from 5 Mb to 15 Mb on Chr 04 as my computer is not able to handle the complete bam file
df_2 <- df[1 : 10032643, ]

# provide col names
colnames(df_2) <- c("chr", "pos", "depth")

# create plot
# df_2$pos <- factor(df_2$pos)
df_2$pos <- as.numeric(as.vector(df_2$pos))
p1 <- ggplot(data = df_2, aes(x = pos, y = depth)) +
  geom_line() +
  theme_minimal()

p1

# save plot as tiff image
tiff("Q_alba_Chr4_5mb-15mb_coverage.tiff", units="in", width=8, height=5, res=200)
p1
dev.off()
```

Here is the image - [Q_alba_HapB_Chr4_5mb-15mb_coverage.tiff](https://drive.google.com/file/d/1SN62MFGrYR3Cb9MMfn6_aU6cebIF71GV/view?usp=sharing)


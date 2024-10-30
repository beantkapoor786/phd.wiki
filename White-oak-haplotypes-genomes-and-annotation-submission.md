Huahahaha! If you are here, I already pity you. You are in for a ride for my friend. This process is gonna haunt you for weeks so buckle up. Okay so in this case we have two white oak haplotypes and their respective annotations and we need to submit them both. I tried a lot of different ways to do this however I am gonna talk about the most straightforward way to perform this task. First, create a BioSample entry on NCBI for your individual. Note, that ONLY ONE BioSample needs to be created. Use this link to do that - https://submit.ncbi.nlm.nih.gov/subs/biosample/

Then, weirdly, TWO BioProjects needs to be created, one for each haplotype. Use this link to do that - https://submit.ncbi.nlm.nih.gov/subs/bioproject/

This way you have two BioProject:BioSample pairs. For white oak hap A and hap B, here they are -
```
PRJNA1021599 : SAMN38710690 - Haplotype 1
PRJNA1049782 : SAMN38710887 - Haplotype 2
```

Once, you have that, email NCBI (genomes@ncbi.nlm.nih.gov) and ask them for "Locus tag prefix" for each haplotype. You need these tags if you have annotations to be submitted. If not, honestly I envy you, but you don't need to worry about it then. This is the email I got
```
The following are the locus-tag prefixes that we generated for each unique
BioProject/BioSample pair:

PRJNA1021599/SAMN38710690:  UY098
PRJNA1049782/SAMN38710690:  UY104
```
Also, some useful information in another email - 
```
After they have been created, write and ask us for the locus_tag prefix 
for each BioProject:BioSample pair.  That is the fastest way to get them 
in this situation which so far has been uncommon.

When you are ready to submit the assemblies, please choose the 
"Pseudohaplotypes (also called haplotypes) of one or more diploid assemblies" 
option and submit them both together, as described here 
https://www.ncbi.nlm.nih.gov/genbank/diploid_haps/


FYI, iin our experience it is unusual for both haplotypes to be annotated.  
Usually, only the better assembly is annotated.
```
Guess what, we are doing a better job than most people. We have both the haps annotations. Now, go to NCBI and create a new Genome submission here - https://submit.ncbi.nlm.nih.gov/subs/genome/. Fill in all the information and both the haps and their annotations will be submitted here.

Now, go to this page to create a template file for each haplotype - https://submit.ncbi.nlm.nih.gov/genbank/template/submission/. Download both template files (Hap A and Hap B) and scp them to the server.

White oak ncbi submission directories -
```
/pickett_flora/projects/white_oak/version_4/4.2.0/ncbi_submission/1_Hap_A
/pickett_flora/projects/white_oak/version_4/4.2.0/ncbi_submission/2_Hap_B
```
Okay, so now download the table2asn software if you don't have it from here - https://www.ncbi.nlm.nih.gov/genbank/tbl2asn2/. Gunzip and make it executable. Now you need genome fasta file and annotation file (gff3) for this command to run. If you have multiple annotation files, choose the one with exon features.

Hap A -
```bash
./linux64.table2asn -M n -c w -euk -t template-hap1.sbt -gaps-min 10 -locus-tag-prefix UY098 -l proximity-ligation -j "[organism=Quercus alba]" -i Qalba_4.2.0.HapA.fsa -f Qalba_4.2.0.HapA.genes.gff3 -o Qalba_4.2.0.HapA_v1.sqn -Z -V b
```

Hap B -
```bash
./linux64.table2asn -M n -c w -euk -t template-hap2.sbt -gaps-min 10 -locus-tag-prefix UY104 -l proximity-ligation -j "[organism=Quercus alba]" -i Qalba_4.2.0.HapB.fasta -f Qalba_4.2.0.HapB.genes.gff3 -o Qalba_4.2.0.HapB_v1.sqn -Z -V b
```

If you are lucky enough no error level messages will be there in `.stats` file and you can submit your files using FTP instructions inside the NCBI Genome submission.


Guess what, after submitting to NCBI, we already have an error for both the genomes and here it is -

Hap A -
```
SUBID     	BioProject	BioSample	Organism
--------------------------------------------------------
SUB14033032	PRJNA1021599	SAMN38710690	Quercus alba

[] We ran your sequences through our Contamination Screen. The screen found 
contigs that need to be trimmed and/or excluded. The results are in the 
Contamination.txt file posted in your submission on the WGS submission portal 
https://submit.ncbi.nlm.nih.gov/subs/genome/. More details about the 
contamination screening process are available at https://github.com/ncbi/fcs

GenBank staff will automatically remove contaminants that are found to be 
the entire sequence or at the end of a sequence, and will post the reports 
and edited fasta file to the submission portal. Note that internal contamination 
will not be automatically removed since the sequence may be misassembled and 
therefore should be split at the contamination and resubmitted as separate sequences.
In addition, we do not automatically remove mitochondrial sequences in 
eukaryotic submissions. 

If you selected the submission portal option "Do not automatically trim or 
remove sequences identified as contamination" then you will need 
to adjust the sequences appropriately and then resubmit your sequences. 
After you remove the contamination, trim any Ns at the ends of the sequence 
and remove any sequences that are shorter than 200 nt and not part of a 
multi-component scaffold.

WARNING: If we do not hear from you by $(add.days,14), your 
submission will be deleted from the processing queue.

Note that mismatches between the name of the adaptor/primer identified in the screen 
and the sequencing technology used to generate the sequencing data should not be used 
to discount the validity of the screen results as the adaptors/primers of many 
different sequencing platforms share sequence similarity.


Adaptor:
[] Some of the sequences hit primers or adaptors used in Illumina, 
454, or other sequencing strategies or platforms.  Adaptor at the 
end of a sequence should be removed. However, if adaptors are 
present within sequences then you should strongly consider 
splitting the sequences at the adaptor because the adaptor sequence 
could have been the region of overlap, causing a misassembly.


Screened 787 sequences, 795,468,006 bp.
24 sequences to exclude, 7 sequences to trim

Exclude:
Sequence name, length, apparent source
Qalba_4.2.0_HapA_scaffold_101	51778	anml:insects
Qalba_4.2.0_HapA_scaffold_103	51227	anml:insects
Qalba_4.2.0_HapA_scaffold_104	51203	anml:insects
Qalba_4.2.0_HapA_scaffold_175	49541	anml:insects
Qalba_4.2.0_HapA_scaffold_176	49386	anml:insects
Qalba_4.2.0_HapA_scaffold_179	49023	anml:insects
Qalba_4.2.0_HapA_scaffold_189	44622	anml:insects
Qalba_4.2.0_HapA_scaffold_197	42447	anml:insects
Qalba_4.2.0_HapA_scaffold_198	42217	anml:insects
Qalba_4.2.0_HapA_scaffold_205	41191	anml:insects
Qalba_4.2.0_HapA_scaffold_207	40856	anml:insects
Qalba_4.2.0_HapA_scaffold_211	40042	anml:insects
Qalba_4.2.0_HapA_scaffold_216	39612	anml:insects
Qalba_4.2.0_HapA_scaffold_223	38789	anml:insects
Qalba_4.2.0_HapA_scaffold_227	37908	anml:insects
Qalba_4.2.0_HapA_scaffold_29	113553	anml:insects
Qalba_4.2.0_HapA_scaffold_290	30714	anml:insects
Qalba_4.2.0_HapA_scaffold_310	29346	anml:insects
Qalba_4.2.0_HapA_scaffold_324	28390	anml:insects
Qalba_4.2.0_HapA_scaffold_339	27400	anml:insects
Qalba_4.2.0_HapA_scaffold_48	81770	anml:insects
Qalba_4.2.0_HapA_scaffold_52	77471	anml:insects
Qalba_4.2.0_HapA_scaffold_91	55208	anml:insects
Qalba_4.2.0_HapA_scaffold_95	54328	anml:insects


Trim:
Sequence name, length, span(s), apparent source
Qalba_4.2.0_HapA_Chr02	94730481	41665162..41665206	adaptor:NGB00972.1
Qalba_4.2.0_HapA_Chr04	91736133	60280734..60280824	adaptor:NGB00972.1
Qalba_4.2.0_HapA_Chr12	41192000	295383..295427	adaptor:NGB00972.1
Qalba_4.2.0_HapA_scaffold_1	1360053	948123..948167	adaptor:NGB00972.1
Qalba_4.2.0_HapA_scaffold_1	1360053	1016517..1016554	adaptor:NGB00972.1
Qalba_4.2.0_HapA_scaffold_382	21615	2628..2672	adaptor:NGB00972.1
Qalba_4.2.0_HapA_scaffold_4	611910	238285..238314	adaptor:NGB00972.1
Qalba_4.2.0_HapA_scaffold_66	66415	66367..66415	adaptor:NGB00972.1
```

Hap B -
```
SUBID     	BioProject	BioSample	Organism
--------------------------------------------------------
SUB14033032	PRJNA1049782	SAMN38710690	Quercus alba

[] We ran your sequences through our Contamination Screen. The screen found 
contigs that need to be trimmed and/or excluded. The results are in the 
Contamination.txt file posted in your submission on the WGS submission portal 
https://submit.ncbi.nlm.nih.gov/subs/genome/. More details about the 
contamination screening process are available at https://github.com/ncbi/fcs

GenBank staff will automatically remove contaminants that are found to be 
the entire sequence or at the end of a sequence, and will post the reports 
and edited fasta file to the submission portal. Note that internal contamination 
will not be automatically removed since the sequence may be misassembled and 
therefore should be split at the contamination and resubmitted as separate sequences.
In addition, we do not automatically remove mitochondrial sequences in 
eukaryotic submissions. 

If you selected the submission portal option "Do not automatically trim or 
remove sequences identified as contamination" then you will need 
to adjust the sequences appropriately and then resubmit your sequences. 
After you remove the contamination, trim any Ns at the ends of the sequence 
and remove any sequences that are shorter than 200 nt and not part of a 
multi-component scaffold.

WARNING: If we do not hear from you by $(add.days,14), your 
submission will be deleted from the processing queue.

Note that mismatches between the name of the adaptor/primer identified in the screen 
and the sequencing technology used to generate the sequencing data should not be used 
to discount the validity of the screen results as the adaptors/primers of many 
different sequencing platforms share sequence similarity.


Adaptor:
[] Some of the sequences hit primers or adaptors used in Illumina, 
454, or other sequencing strategies or platforms.  Adaptor at the 
end of a sequence should be removed. However, if adaptors are 
present within sequences then you should strongly consider 
splitting the sequences at the adaptor because the adaptor sequence 
could have been the region of overlap, causing a misassembly.


Screened 565 sequences, 792,649,660 bp.
2 sequences to exclude, 3 sequences to trim

Exclude:
Sequence name, length, apparent source
Qalba_4.2.0_HapB_scaffold_13	238084	prok:CFB group bacteria
Qalba_4.2.0_HapB_scaffold_39	113553	anml:insects


Trim:
Sequence name, length, span(s), apparent source
Qalba_4.2.0_HapB_Chr04	88636000	10065448..10065492	adaptor:NGB00972.1
Qalba_4.2.0_HapB_Chr08	65022269	8460214..8460259	adaptor:NGB00972.1
Qalba_4.2.0_HapB_scaffold_130	42000	24578..24626	adaptor:NGB00972.1
```
Talk to Dr. Staton and figure out the next steps.

***

**NOTE** -
All the files have been fixed (see [[White Oak Genome Version 4.3.0]] for details) and we can try again. New files are in `/pickett_flora/projects/white_oak/version_4/4.3.0/final_files`

***

Okay so, Dr. Staton has fixed both haps in lightning speed. Let's use these new "uncontaminated" genomes and submit them again. We will have to make new directories to keep these versions separate -
```
/pickett_flora/projects/white_oak/version_4/4.3.0/ncbi_submission/1_HapA
/pickett_flora/projects/white_oak/version_4/4.3.0/ncbi_submission/2_HapB
```
Hap A -
```bash
/pickett_flora/software/linux64.table2asn -M n -c w -euk -t template-hap1.sbt -gaps-min 10 -locus-tag-prefix UY098 -l proximity-ligation -j "[organism=Quercus alba]" -i Qalba_4.3.0.HapA.fasta -f Qalba_4.3.0.HapA.genes.gff3 -o Qalba_4.3.0.HapA_v1.sqn -Z -V b
```
Hap B -
```
/pickett_flora/software/linux64.table2asn -M n -c w -euk -t template-hap2.sbt -gaps-min 10 -locus-tag-prefix UY104 -l proximity-ligation -j "[organism=Quercus alba]" -i Qalba_4.3.0.HapB.fasta -f Qalba_4.3.0.HapB.genes.gff3 -o Qalba_4.3.0.HapB_v1.sqn -Z -V b
```

Okay, so NCBI is being a beyotch and said that these new ones contain adapter contamination. We need to remove them. Dr. Staton will graciously take care of this again. Here are the new error reports. 

Hap A -

```
Trim:
Sequence name, length, span(s), apparent source
Qalba_4.2.0_HapA_Chr02	94730481	41665207..41665252	adaptor:NGB00972.1
Qalba_4.2.0_HapA_Chr12	41192000	295336..295382	adaptor:NGB00972.1
Qalba_4.2.0_HapA_scaffold_1	1360053	948168..948197	adaptor:NGB00972.1
Qalba_4.2.0_HapA_scaffold_382	21615	2673..2714	adaptor:NGB00972.1
```
Hap B -
```
Trim:
Sequence name, length, span(s), apparent source
Qalba_4.2.0_HapB_Chr04	88636000	10065405..10065447	adaptor:NGB00972.1
Qalba_4.2.0_HapB_Chr08	65022269	8460260..8460280	adaptor:NGB00972.1
```
Files have been fixed again. They are in the same folder - `/pickett_flora/projects/white_oak/version_4/4.3.0/final_files`. This time I ran the NCBI fcs adapter contamination screen on these files before submitting and no error was found. So, NCBI - please be a good boy and accept these files. Otherwise, Dr. Staton and I will lose our minds.
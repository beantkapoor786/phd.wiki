Okay, the day has come which I dreaded the most. We have to submit the genome AND annotation files to NCBI. So, let's document it really well so that I don't have to figure this out again. NCBI needs only two files - genome fasta file and GFF3 file. First of all, we have to create a template file for the submission (https://submit.ncbi.nlm.nih.gov/genbank/template/submission/). Fill out all the required entries and then download the template file on your local computer. Scp it to the server. (`template.sbt`) 

Base directory - `/pickett_flora/projects/quercus_rubra/quercus_rubra_genome/q_rubra_v2.1/ncbi_submission`  

then, we need to work on the fasta file. first we need to change it's suffix to fsa. no idea why, stupid people.  
```bash
cp ../assembly/Qrubra_687_v2.0.fa .
mv Qrubra_687_v2.0.fa Qrubra_687_v2.0.fsa
```
Sooo, the thing is NCBI folks need more information on the header lines of the fasta file which we do not have. So, we can add that info with the command line arguments. Honestly, I am like 70% sure what I am doing is right which is an okay number I think.

okay let's download the table2asn software, it binds all assembly and annotation files into one.
```bash
wget https://ftp.ncbi.nlm.nih.gov/asn1-converters/by_program/table2asn/linux64.table2asn.gz
gunzip linux64.table2asn.gz
```
make it executable, WHY THE F IT'S NOT ALREADY EXECUTABLE
```bash
chmod u+x linux64.table2asn
```
soft link annotation file to this directory
```bash
ln -s ../annotation/Qrubra_687_v2.1.gene.gff3 .
```
run this command, don't even ask what all the flags do, read them yourself [here](https://www.ncbi.nlm.nih.gov/genbank/table2asn/?utm_source=ncbi_insights&utm_medium=referral&utm_campaign=table2asn-updated-20230706#fsa).
```bash
./linux64.table2asn -M n -c w -euk -t template.sbt -gaps-min 10 -l paired-ends -j "[organism=Quercus rubra]" -i Qrubra_687_v2.0.fsa -f Qrubra_687_v2.1.gene.gff3 -o output_file.sqn -Z -V b
```
PROBLEM!! - we need a `locus_tag_prefix` for this submission which I cannot find. So, I have emailed NCBI people to please let me know how to find it. That means it's a wrap for today! GO HOMEEEEEEEEEEEEEEEEEE.  

Okay new day new beginnings but same problems. NCBI emailed me back with the `locus_tag_prefix`, we will use it to generate the `.sqn` file. But BUT BUT!!!! NCBI server is down today :( crying in the corner...
LET'S USE THE UPDATED COMMAND
```bash
./linux64.table2asn -M n -c w -euk -t template.sbt -gaps-min 10 -locus-tag-prefix RGQ29 -l paired-ends -j "[organism=Quercus rubra]" -i Qrubra_687_v2.0.fsa -f Qrubra_687_v2.1.gene.gff3 -o output_file.sqn -Z -V b
```
This command generated a `.stats` file which says that there are 2 error level messages. Let's try to correct them. We think that UTRs might be causing this issue. Let's remove them and then try the `table2asn` command.
```bash
grep -v "UTR" Qrubra_687_v2.1.gene.gff3 > Qrubra_687_v2.1.gene_corrected.gff3

./linux64.table2asn -M n -c w -euk -t template.sbt -gaps-min 10 -locus-tag-prefix RGQ29 -l paired-ends -j "[organism=Quercus rubra]" -i Qrubra_687_v2.0.fsa -f Qrubra_687_v2.1.gene_corrected.gff3 -o output_corrected.sqn -Z -V b
```
IT WORKED!!!! No errorssssssss wohooooooooooo!
```bash
mv output_corrected.sqn Qrubra_687_v2.1_annotation.sqn
```
Let's try uploading it to NCBI using ftp connection. Instructions on NCBI submission portal. So, after submitting the file, NCBI will process it and runs through their contamination software to check for fungi, bacteria, insect, chloroplast, mitochondria etc. And guess what, it's my lucky day cause red oak genome has some contamination in it.
```
SUBID     	BioProject	BioSample	Organism
--------------------------------------------------------
SUB13813596	PRJNA938173	SAMN33427328	Quercus rubra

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

Note that mismatches between the name of the adaptor/primer identified in the screen 
and the sequencing technology used to generate the sequencing data should not be used 
to discount the validity of the screen results as the adaptors/primers of many 
different sequencing platforms share sequence similarity.


Skipped 1,593 same as before; no new sequences to screen.
Note: 12 sequences with runs of Ns 10 bp or longer (or those longer that 20 MB) were split before comparing.
30 sequences to exclude, 1 sequence to trim

Exclude:
Sequence name, length, apparent source
scaffold_1308	30643	anml:insects
scaffold_1327	30300	anml:insects
scaffold_1401	28511	anml:insects
scaffold_1546	24693	anml:insects
scaffold_1556	24561	anml:insects
scaffold_1769	20438	anml:insects
scaffold_1800	20012	fung:ascomycetes
scaffold_1813	19650	anml:insects
scaffold_1829	19431	fung:ascomycetes
scaffold_1859	18733	anml:insects
scaffold_1900	18176	fung:ascomycetes
scaffold_1914	17892	fung:ascomycetes
scaffold_1918	17843	fung:ascomycetes
scaffold_1945	17422	fung:ascomycetes
scaffold_1947	17378	fung:ascomycetes
scaffold_1949	17362	fung:ascomycetes
scaffold_1970	17058	fung:ascomycetes
scaffold_1976	16969	fung:ascomycetes
scaffold_2010	16467	fung:ascomycetes
scaffold_2019	16398	fung:ascomycetes
scaffold_2027	16255	fung:ascomycetes
scaffold_2073	15495	fung:ascomycetes
scaffold_2079	15399	anml:insects
scaffold_2091	14995	fung:ascomycetes
scaffold_2116	14593	anml:insects
scaffold_2130	14295	anml:insects
scaffold_2368	8452	fung:ascomycetes
scaffold_2456	6705	fung:ascomycetes
scaffold_2496	5855	fung:ascomycetes
scaffold_580	55017	anml:insects


Trim:
Sequence name, length, span(s), apparent source
scaffold_2489	5961	1..1695	vector/etc-not_cleaned
```
I checked GFF3 file to see if these scaffolds have any gene annotations and they do. Next step is to talk to Dr. Staton about how to proceed. No idea when this nightmare will be over.

So, after talking to Dr. Staton, we have to remove these scaffolds and then upload the files. We will lose 85 genes here.
```bash
# soft link a script to remove contigs
ln -s ../../../scripts/extract_seqs.py .

# create a file and paste the error message from ncbi here
vi ncbi_error.txt

# just extract the names of the contaminated scaffolds
cut -f 1 ncbi_error.txt > contaminated_scaffolds.txt

# use python script to remove them
python extract_seqs.py Qrubra_687_v2.0.fsa contaminated_scaffolds.txt mapped.fa Qrubra_687_v2.0_corrected.fsa

# remove all those scaffolds from gff3 file too
grep -Ev 'scaffold_1308|scaffold_1327|scaffold_1401|scaffold_1546|scaffold_1556|scaffold_1769|scaffold_1800|scaffold_1813|scaffold_1829|scaffold_1859|scaffold_1900|scaffold_1914|scaffold_1918|scaffold_1945|scaffold_1947|scaffold_1949|scaffold_1970|scaffold_1976|scaffold_2010|scaffold_2019|scaffold_2027|scaffold_2073|scaffold_2079|scaffold_2091|scaffold_2116|scaffold_2130|scaffold_2368|scaffold_2456|scaffold_2496|scaffold_580|scaffold_2489' Qrubra_687_v2.1.gene_corrected.gff3 > Qrubra_687_v2.1.gene_corrected_v2.gff3

# now, run the table2asn command again and upload the sqn file
./linux64.table2asn -M n -c w -euk -t template.sbt -gaps-min 10 -locus-tag-prefix RGQ29 -l paired-ends -j "[organism=Quercus rubra]" -i Qrubra_687_v2.0_corrected.fsa -f Qrubra_687_v2.1.gene_corrected_v2.gff3 -o Qrubra_687_v2.1_annotation.sqn -Z -V b
```

Okay, I am back cause after about a month of the submission we got an error again. This is the error -
```
WARNING: valid [SEQ_FEAT.DuplicateFeat] Features have identical intervals, but labels differ FEATURE: mRNA: hypothetical protein <246>  [(lcl|LG1:369423-371756, 373639-373835, 373940-374069)] [lcl|LG1: delta, dna len= 50072950]
WARNING: valid [SEQ_FEAT.DuplicateFeat] Features have identical intervals, but labels differ FEATURE: CDS: hypothetical protein <247>  [(lcl|LG1:369423-371756, 373639-373835, 373940-374069)] [lcl|LG1: delta, dna len= 50072950] -> [gnl|RGQ29|Qurub.01G008100.2.v2.1.CDS.1]
```
There are thousands of these lines. Basically, NCBI only cares about exons so this time I have used the gene exons gff file, removed anything but primary transcript and used `table2asn` command again.  
```bash
python keep_primary_transcripts.py Qrubra_687_v2.1.gene_exons.gff3 Qrubra_687_v2.1.gene_exons_primary_transcript.gff3

./linux64.table2asn -M n -c w -euk -t template.sbt -gaps-min 10 -locus-tag-prefix RGQ29 -l proximity-ligation -j "[organism=Quercus rubra]" -i Qrubra_687_v2.0_corrected.fsa -f Qrubra_687_v2.1.gene_exons_primary_transcript.gff3 -o Qrubra_687_v2.1_annotation_v3.sqn -Z -V b
```

Upload the `.sqn` file to NCBI servers and wait for their response.
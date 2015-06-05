#### 05/28/15 - To Discuss ####

1: BLAST improvements like RAPSearch (and LAST?) improve orders-of-magnitude on BLAST speeds - is PALADIN still novel enough?  (See Gittir conversation).  Should we incorporate any of these elements in, like a reduced amino acid set?

2: Currently, PALADIN accounts for the issue of not always choosing the proper frame during ORF detection (i.e. when the stop codon is outside the read) by indexing the reference in all six frames for each CDS entry, - the effect of this is regardless of what frame the codons of the read get translated to AA in, that AA sequence will map to one of the 6 reference entries.  However, a primary metagenomic goal is to be able to align reads against a protein reference database, like UniProt.  These databases are typically distributed as protein sequences (by design or necessity) and not the corresponding nucleotide transcripts, and therefor a frameshifted reference cannot be created (due to the inherent ambiguity of the original codons for any two contiguous amino acids).  When I did the testing in the past, I didn't account for this when using a protein database that was created in just 1 frame, and sometimes the alignments would work really well (if the ORFs happened to be in the correct frames for that read set), and other times they would be awful.  When I aligned against the metagenomic readset last night, overall it did badly, as more were misaligned.

Because of this, my thought is to instead move the process of encoding across multiple frames to the read alignment side (and not during the index process).  During the ORF detection process, the .PRO file (protein sequence FASTA) will be written with proteins encoded from any valid ORF, not just the first one when they tie in length.  Then, after alignment has taken place, before the SAM file is generated, PALADIN will internally check competing (per frame) alignments per aligned sequence, and pick the one that aligned the best.  That way, we aren't artificially inflating/deflating the percentage of mapped reads we get.  

Additionally, the efficiency may actually be helped, and memory usage will be 6 times less, as currently I'm always translating and indexing all 6 frames of each CDS during the index (and hence during the MEM process it has 6 times more BWT and SA to traverse).  The read process will only translate when necessary, and the BWT/SA space will be 6 times smaller, so overall it should be faster. 

#### 05/28/15 - Discussed ####

In response to items above - PALADIN is still novel as RAPSearch and associated tools are BLAST based, and slower.  Changes to protein generation algorithm will be implemented as discussed above.

Focus of project was reiterated - we want to ensure our message for the paper (and development direction of PALADIN) is oriented toward quick metagenomic alignment for the purpose of discovering effective functionality (genes and associated metabolic pathways - both specific and GO-based groupings) - and not for taxonomic identification and classification (though PALADIN could be used in many ways (even unpredicted) other than our primary goal, including this).  

To accomplish this, our target reference database will be UniProt.  This presents a few technical challenges:

1.  PALADIN currently does not align well directly from a protein database without the original DNA transcripts (per the issue mentioned above).  This is to be fixed by implementing the change above.

2.  For baseline/testing purposes, we want to compare BWA/DNA to Novo/Degen DNA to PALADIN.  Since we will be using the Uniprot DB as the reference in PALADIN, we will need the corresponding DNA sequences for the first two tests.  However, UniProt does not directly offer the corresponding nucleotide sequence for each protein sequence (as mentioned on their site here: http://www.uniprot.org/help/canonical_nucleotide.  However, these DNA sequences are technically obtainable via included source/database information for each entry.  Jordan will be using previous work he's done with the UniProt database on another project to obtain, check for the correct corresponding entry, and compile into the corresponding complete multi FASTA with matching sequence headers.  Then all three tests will be using the equivalent starting reference.

3.  We will also want to remove (if present) our source genomes from which we generated our reads from the UniProt references (both protein and DNA) while testing.  We know these sections will align extremely well since they are identical (sans the simulated read errors), and we want to reduce this bias. We may want to experiment by extending this out to also exclude up to certain similiar species for the same reason - to be determined empirically.

After this step (impelementing fixes/additional functionality to PALADIN and compiling this nucleotide reference and testing), we'll need to actual look at how well PALADIN is matching genes in the UniProt database.  For those that don't directly match, we'll want to use Gene Ontology information associated with each UniProt entry to determine how closely and how they matched for GO domain/attribute.  There are a number of ways of directions we could go with analysis at this point - to revisit when closer.  

Also, additional items to be implemented in PALADIN (To-Do list has been updated with these - some new, some existing):

1.  Fixes to multi-frame alignment mentioned above.
2.  Functionality to directly specify protein database instead of FASTA/GFF during the index phase. If protein reference directly given, CDS parsing stage and .PRO generation will be skipped.  Lack of .PRO file will also indicate to alignment phase that original sequence is AA
3.  Command line argument to indicate BAM generation instead of SAM
4.  Command line argument to generate a gene or GO oriented output instead of alignment data
5.  Re-alignment from protein to nucleotide in SAM/BAM.  May not be used often, but easy to implement and potentially useful.

#### 06/04/15 - To Discuss ####

To review, one major implementation item was to move the encoding of codons to AA across each read frame (to allow false-positive ORF detected AA sequences to match) from the index process to the alignment ORF generation process.  This was necessary if we wanted to allow direct use of a protein database as a reference, such as UniProt - as we wouldn't be able to encode AA sequences from all six frames of a database already in AA format.  

Moving the process to when ORFs are encoded into protein strings proved to be difficult for many reasons which we can discuss during our meeting (I have an extensive excel spreadsheet with results and reasons for each result).  However, long story short, I implemented 10 different algorithms to test out how effective paladin was.  I used 3 overview metrics to judge effectiveness:

1.  If the original nucleotide sequence was required for the reference, or if a protein database could be used
2.  Speed (alignment time in CPU seconds)
3.  Reads mapped

And tried these 10 different algorithms (descriptions a little cryptic, will explain in person):

1	Reference 6 frames, first full ORF per read seq, SE  
2	Reference correct frame, first full ORF across 6 frames per read seq, filtered, SE  
3	Reference correct frame, first full ORF, SE  
4	Reference correct frame, all full ORFs per read seq, filtered, SE  
5	Reference correct frame, all full ORFs per read seq allowing 1 stop, filtered, SE  
6	Reference correct frame, best ORF by stats (best triplet) per read seq, SE  
7	Reference correct frame, best ORF by stats (best triplet) (>33%) per read seq , SE  
8	Reference correct frame, best ORF by stats (GC) (>33%), SE  
9	Reference correct frame, all full ORFs per read seq, filtered, PE (PEAR), min 400nt  
10	Reference correct frame, all full ORFs per read seq, filtered, PE (Hint)  

It came down to being a tradeoff between the three metrics, 1 will always be worse than the other three.

More importantly though, I realized after doing some research into codon frequencies and ORF statistics (especially with overlapping ORFs on the antisense strand and erroneous ORFs in short sequences):

http://www.ncbi.nlm.nih.gov/pubmed/9544406  
http://www.ncbi.nlm.nih.gov/pubmed/8208617  
http://www.ncbi.nlm.nih.gov/pubmed/9266684  

That even 250 bp reads are still too short to accurately filter out erroneous ORFs that exist due to codon bias in CDS - many read sequences have 3-4 frames that are open, even at 250 bp length. Because of this, detected ORFs will often be on the wrong frame or even in an intragenic region. This causes different issues for each method.

While the end result of this means anything less than all 6 frames encoded (either during indexing or during ORF detection) involved will always lead to fewer reads mapped, the number of mapped reads isn't reflective on how many genes are mapped.  Even in scenarios where only 20% of reads are mapped, almost 100% of genes are still mapped and found.  There are enough in-frame, correct ORFs detected to map to the genes.  I am guessing the exact relationship between reads mapped and genes mapped will depend on the coverage levels of the particular genome in the metagenomic sample, combined with the particular codon bias that species has.

Given this, depending on what an individual's goals are (either gene detection, or read alignment at the protein level), we can tune the algorithm one of two ways.  Out of the 10 algorithms, 3 of them represent the best of each evaluation metric, and the user can choose which one they want to use depending on their needs.

I think the actual numbers will demonstrate what is described above a lot better - we can discuss tomorrow.  

#### 06/04/15 - Discussed ####

Most of the session was spent reviewing statistics from the trial runs of the 10 different algorithm variants mentioned above.  A few highlights past this though:

1.  As seen on the Excel sheet, algorithm 1, 2, and 3 represent the extreme end of each metric (requiring nucleotide sequence for index, speed, and read-mapping accuracy).  It's likely we'll program paladin to allow selection of one of these algorithm types depending on the user's needs.  Dan also suggested a multi-pass/pipeline approach in which variants can be combined in a filtering manner to reduce input domain - thereby speeding up a normally slower algorithm.  Essentially, we'd be combining algorithms to even out the extremes of each metric.  Instead of being 100 speed, 50 accuracy, we'd be 75 speed, 75 accuracy (abstractly speaking).  This approach will be another option in paladin.

EDITING...
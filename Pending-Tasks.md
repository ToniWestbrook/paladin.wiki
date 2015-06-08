####Research, Design, Development####
- [ ] 
- [ ] Post-processing functionality (SAM translation, embedding protein info, BAM generation, output options)
- [ ] Add command arguments for indexing a protein reference
- [ ] Options refinement (remove BWA options not usable/relevant to PALADIN, ensure argument checking works with new PALADIN related options
- [ ] Code cleanup

- [X] Memory leak in sequence header name parsing issue (causing huge amounts of memory to be used)
- [X] Build nucleotide sequence database for each corresponding protein sequence in the UniProt database (for the 95% where possible)
- [X] Move multi-frame protein translation from indexing to alignment - then choose best alignments during SAM output
- [X] Research reference set used by PhyloSift, clone environment in PALADIN
- [X] Add command arguments for ORF length


####Testing and Verification####
- [ ] Complete tests on stop codon frequency frame order method of ORF detection hinting
- [ ] Complete tests on GC content vs wobble position method of ORF detection hinting
- [ ] Retest seed, ORF filter length, and BLAST comparison with new algorithm
- [ ] Test with metagenomic read
- [ ] Test with 150 sized reads
- [ ] Verify alignment of mapped reads, develop error measure, look for patterns/recurring issues in misalignment

- [X] Initial test of ORF detection strategies (See initial list [here](https://github.com/twestbrookunh/paladin/wiki/Discussion-Items#060415---to-discuss))

####Paper####
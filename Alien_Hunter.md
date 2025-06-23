# Alien_Hunter
## Alien_hunter is an application for the prediction of putative Horizontal Gene Transfer (HGT) events with the implementation of Interpolated Variable Order Motifs (IVOMs).
[Software Site](https://www.sanger.ac.uk/tool/alien_hunter/)

### Setup (M3 MacBook Pro)
**Dependencies:**  
Perl: `perl -v`: 5.34.1  
Java JDK: `javac -version`: 21.0.6  
  
**Steps:**  
Created a directory:  
`/Users/Snacks/software/Alien_hunter`  
  
Downloaded the alien_hunter.tar.gz file and moved it into the directory.  
  
Extracted the file:  
`tar -xzf alien_hunter.tar.gz`  
  
This created the directory `/Users/Snacks/software/Alien_hunter/alien_hunter-1.7` containing all Alien_Hunter files.  
  
To view the main page of Alien_Hunter (options, etc.), run the following while in the `alien_hunter-1.7` directory: `./alien_hunter`  
  
### Execution
Moved to the appropriate directory:  
`cd /Users/Snacks/software/Alien_hunter/alien_hunter-1.7`  
  
Started a run using my lpD04 genomic fasta file:  
`./alien_hunter /Users/Snacks/software/Alien_hunter/lpD04_assembly_simpleheader.fasta lpD04.alien`  
  
Ran successfully, took about 3 minutes to complete.

### Interpretation (draft)
A higher threshold score indicates a higher deviation from the rest of the sequence, and thus a greater probability that the region/sequence was acquired via HGT.
# Efficient software for phylogenomic inference
[Website](https://iqtree.github.io/)

## Setup
I am currently running IQ-TREE 2.2.5 on the Moran-Ochman POD (as of 7/8/25)  
_NOTE: There is a newer version...upd8!_  

## Prepping a clean alignment
I use Muscle to align sequences, and ClipKIT to trim them before running IQ-TREE.  
  
Here is my code for making a tree of putative adhesin genes:  
Move file to server  
`scp -r /Users/Snacks/Grad_School/Moran_Lab/Projects/Orbaceae/whole_genome_sequencing/operon-mapper/fimA_og/predicted_fim_adhesin_sequences_rn.fasta lep2594@ochmcomp02.ccbb.utexas.edu:/stor/work/Ochman/laila/Orbaceae/operonista`  
  
Align sequences using Muscle (check version...):  
_(muscle_env) /stor/home/lep2594/Orbaceae/Whole_Genome_Analysis/operonista:_ 
`muscle -align predicted_fim_adhesin_sequences_rn.fasta -output predicted_fim_adhesin_align.fasta`
  
Trim sequences using ClipKIT:  
_(ClipKIT_env) /stor/home/lep2594/Orbaceae/Whole_Genome_Analysis/operonista:_ `clipkit predicted_fim_adhesin_align.fasta -o predicted_fim_adhesin_align.fasta.clipkit`

## Running IQ-TREE
Note: I recommend running this in Screen to avoid losing connection and interrupting the run.  
  
_(iqtree-2.2.5) /stor/home/lep2594/Orbaceae/Whole_Genome_Analysis/operonista:_ `iqtree -s predicted_fim_adhesin_align.fasta.clipkit -m MFP -b 100 -T AUTO`

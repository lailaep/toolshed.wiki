## 091225: Current anvi'o conda environment is `anvi'o-8.0` run via ROSETTA
### Path to conda environment:
`/Users/Snacks/miniconda3_rosetta/envs/anvio-8.0`

### Resources I have set up:  
* [anvi-setup-scg-taxonomy](https://anvio.org/help/main/programs/anvi-setup-scg-taxonomy)  
* [anvi-setup-ncbi-cogs](https://anvio.org/help/main/programs/anvi-setup-ncbi-cogs)  
* [anvi-setup-kegg-data](https://anvio.org/help/main/programs/anvi-setup-kegg-data), which interacts with [anvi-estimate-metabolism](https://anvio.org/help/main/programs/anvi-estimate-metabolism) and [anvi-reaction-network](https://anvio.org/help/main/programs/anvi-reaction-network)  **Took about an hour to finish**
* [anvi-setup-cazymes](https://anvio.org/help/main/programs/anvi-setup-cazymes) 
* [anvi-setup-pfams](https://anvio.org/help/main/programs/anvi-setup-pfams)

### Need to run:
* anvi-setup-interacdome  
* anvi-setup-modelseed-database
* [anvi-setup-pdb-database](https://anvio.org/help/main/programs/anvi-setup-pdb-database) *THIS TAKES LIKE 15 HOURS*
* [anvi-setup-trna-taxonomy](https://anvio.org/help/main/programs/anvi-setup-trna-taxonomy)

### Look into?
* [anvi-setup-user-modules](https://anvio.org/help/main/programs/anvi-setup-user-modules)
 

### I want to set up a new database.  
Workflow: [The anvi'o contigs workflow](https://anvio.org/help/main/workflows/contigs)  
Current database is stored at `/Users/Snacks/Grad_School/Moran_Lab/Projects/Orbaceae/Anvio`  
1. Ran `anvi-run-workflow -w contigs \
                  --get-default-config config-contigs-default.json`
2. Made .txt file containing name and path columns directing to each assembly stored in anvio_assemblies using custom script make_fasta_path_file.py  
3. Need to reformat the fasta files because they have funky stuff sometimes, so wrote custom bash script using `[anvi-script-reformat-fasta](https://anvio.org/help/main/programs/anvi-script-reformat-fasta/)` called reformat_fastas.sh (see files) and ran it by running ./reformat_fastas.sh
4. Ok i had to do a lot of reformatting manually... I have a new script make_fasta_path_file_clean.py that should fix the problems
5. I had to fix the version of pulp, otherwise it throws an error:  
`pip uninstall pulp`, then `pip install pulp==2.7.0`
6. Ran `anvi-run-workflow -w contigs \
                  -c config-contigs-default.json \
                  --save-workflow-graph` OK
7. Ran `anvi-run-workflow -w contigs \
                  -c config-contigs-default.json`  
**Ran into a few issues here with non-ACGTN letters and other things detected in some contigs, had to do some manual reformatting... bleh
8.

## Here is the correct way to initialize the correct bash/conda version:
1. Open Terminal; default should be zsh but we want bash
2. Run:
`bash`
3. Run:
`source ~/miniconda3_rosetta/bin/activate`
4. Run:
`conda init bash`
`bash-3.2$ which conda # check path # output should be /Users/Snacks/miniconda3_rosetta/bin/conda`
5. Run:
`bash` again (may be redundant--just the way I ended up doing things while troubleshooting)
6. Run:
`export PATH=~/miniconda3_rosetta/bin:$PATH` 
7. Run: `conda activate anvio-8.0
which conda #should now point to /Users/Snacks/miniconda3_rosetta/bin/conda
which python which python should point to #/Users/Snacks/miniconda3_rosetta/envs/anvio-8.0/bin/python`
8. Should be good to go...
***

## 071625: Older anvi'o conda environment was `anvi'o-8.0`  [deleted; ARM/osx-64 issues]

`anvi-self-test --suite mini` worked OK  
`anvi-self-test --suite pangenomics` worked OK  

### Resources I have set up:  
[anvi-setup-scg-taxonomy](https://anvio.org/help/main/programs/anvi-setup-scg-taxonomy)  
[anvi-setup-ncbi-cogs](https://anvio.org/help/main/programs/anvi-setup-ncbi-cogs)  
[anvi-setup-kegg-data](https://anvio.org/help/main/programs/anvi-setup-kegg-data), which interacts with [anvi-estimate-metabolism](https://anvio.org/help/main/programs/anvi-estimate-metabolism) and [anvi-reaction-network](https://anvio.org/help/main/programs/anvi-reaction-network)  
[anvi-setup-cazymes](https://anvio.org/help/main/programs/anvi-setup-cazymes)  
  
### I want to set up a new database.  
Workflow: [The anvi'o contigs workflow](https://anvio.org/help/main/workflows/contigs)  
Current database is stored at `/Users/Snacks/Grad_School/Moran_Lab/Projects/Orbaceae/Anvio`  
1. Ran `anvi-run-workflow -w contigs \
                  --get-default-config config-contigs-default.json`
2. Made .txt file containing name and path columns directing to each assembly stored in anvio_assemblies using custom script make_fasta_path_file.py  
3. Need to reformat the fasta files because they have funky stuff sometimes, so wrote custom bash script using `[anvi-script-reformat-fasta](https://anvio.org/help/main/programs/anvi-script-reformat-fasta/)`




3. Tried running `anvi-run-workflow -w contigs \
                  -c config-contigs.json \
                  --save-workflow-graph`  
---> ERROR: `AttributeError: module 'pulp' has no attribute 'list_solvers'. Did you mean: 'listSolvers'?` this is likely due to pulp having been updated; it was 2.8.0 in my current environment, so I ran `pip uninstall pulp` and then `pip install pulp==2.7.0` as suggested [here](https://github.com/zreitz/multismash/issues/15#issuecomment-1961828023); seems to have resolved the error!  
4. Ran `anvi-run-workflow -w contigs \
                  -c config-contigs.json`  
Run finished successfully.
# INITIALIZE ANVIO 
Here is the correct way to initialize Rosetta/bash Anvio:
1. Open Terminal; default should be zsh but we want bash
2. Run:
`exec bash`
3. Check:
`type conda` <- should return something starting with `conda is a function`  
4. Run:
`conda activate anvio-8.0`  
**Note:** If type conda does not say “conda is a function”, run:  
`source ~/miniconda3_rosetta/etc/profile.d/conda.sh`
5. Navigate to (current) working directory:
`cd /Users/Snacks/Grad_School/Moran_Lab/Projects/Orbaceae/Genomics/ANVIO/ORBALES_ALL`

***
# LOG  
Keeping track of various things I've done to set up anvi'o; if you run into any issues, worth digging around in here!  

### 020126: Playing with Pan

Wanted to document this warning, which I may take into consideration...
"WARNING
This pangenome (which you gracefully named as 'ALLINSECTSYM_pan') does not seem
to have any hierarchical clustering of gene clusters it contains. Maybe you
skipped the clustering step, maybe anvi'o skipped it on your behalf because you
had too many gene clusters or something. Anvi'o will do its best to recover from
this situation. But you will very likely not be able to see a hierarchical
dendrogram in the resulting display even if everything goes alright.. In some
cases using a parameter like `--min-occurrence 2`, which would reduce the number
of gene clusters by removing singletons that appear in only one genome can help
solve this issue and make your pangenome great again."  

* I need to run pfams and maybe remake the pangenome??? ugh.

  
### 013026: RESET: ORBALES_ALL wd  
Ok, my last db totally left one of the major genomes I need out, and I want to add some non-Orbales to anvi'o anyway. I am not pasting the exact code (see examples below), but the steps I have completed thus far:

1. Reformatted fastas/fixed filepaths in the .json file
2. Ran contigs wf

### 012326: Pangenomics attempt

First attempt at running `anvi-self-test suite pangenomics` failed...  
Error log:
`# DATE: 23 Jan 26 13:41:41 # CMD LINE: average_nucleotide_identity.py --outdir output --indir /var/folders/x7/z2_j9pkw8xjgv50059bjqc000000gp/T/tmpqcghhjdz --method ANIb --workers 1 Traceback (most recent call last): File "/Users/Snacks/miniconda3_rosetta/envs/anvio-8.0/bin/average_nucleotide_identity.py", line 168, in <module> from pyani import ( File "/Users/Snacks/miniconda3_rosetta/envs/anvio-8.0/lib/python3.10/site-packages/pyani/pyani_graphics.py", line 70, in <module> plt.register_cmap(cmap=pyani_config.CMAP_SPBND_BURD) AttributeError: module 'matplotlib.pyplot' has no attribute 'register_cmap' /private/var/folders/x7/z2_j9pkw8xjgv50059bjqc000000gp/T/tmpzs4dpefk/ANI_LOG.txt (END)`  

ChatGPT suggested downgrading matplotlib to 3.7.3...

`(anvio-8.0) bash-3.2$ conda install -c conda-forge matplotlib=3.7.3` (ran OK)  

Going to create a .yml to preserve current state...  

`conda env export > anvio-8.0.012326.lock.yml`

### making a `genomes-storage.db` for pangenomics
[Link to instructions](https://merenlab.org/2016/11/08/pangenomics-v2/#generating-an-anvio-genomes-storage)   
Making an `external-genomes.txt` file (ran in dir with .db files made previously)

`echo -e "name\tcontigs_db_path" > external-genomes.txt`

`for db in *.db; do`
    `name=$(basename "$db" .db)`
    `path=$(realpath "$db")`
    `echo -e "${name}\t${path}" >> external-genomes.txt`
`done`  

Now making the db:

`anvi-gen-genomes-storage -e external-genomes.txt -o storage-GENOMES.db`  

Now running
`anvi-pan-genome -g storage-GENOMES.db -n orbaceae_pan_blastp_012626 --use-ncbi-blast --num-threads 5`  

Adding information related to the type of host each strain was isolated from:  
`anvi-import-misc-data ../host-groups.txt -p orbaceae_pan_blastp_012626-PAN.db --target-data-table layers`  


### 091225: Current anvi'o conda environment is `anvi'o-8.0` run via ROSETTA  
Path to conda environment:
`/Users/Snacks/miniconda3_rosetta/envs/anvio-8.0`

### RESOURCES_RAN:  
* [anvi-setup-scg-taxonomy](https://anvio.org/help/main/programs/anvi-setup-scg-taxonomy)  
* [anvi-setup-ncbi-cogs](https://anvio.org/help/main/programs/anvi-setup-ncbi-cogs)  
* [anvi-setup-kegg-data](https://anvio.org/help/main/programs/anvi-setup-kegg-data), which interacts with [anvi-estimate-metabolism](https://anvio.org/help/main/programs/anvi-estimate-metabolism) and [anvi-reaction-network](https://anvio.org/help/main/programs/anvi-reaction-network)  **Took about an hour to finish**
* [anvi-setup-cazymes](https://anvio.org/help/main/programs/anvi-setup-cazymes) 
* [anvi-setup-pfams](https://anvio.org/help/main/programs/anvi-setup-pfams)
* [anvi-setup-pdb-database](https://anvio.org/help/main/programs/anvi-setup-pdb-database) *THIS TAKES LIKE 15 HOURS*
* anvi-setup-interacdome  
* anvi-setup-modelseed-database
* [anvi-setup-trna-taxonomy](https://anvio.org/help/main/programs/anvi-setup-trna-taxonomy)  
  
Look into?
* [anvi-setup-user-modules](https://anvio.org/help/main/programs/anvi-setup-user-modules)
 
## DATABASE_SETUP 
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
***
# ANVIO SETUP [OLDER; KEEPING FOR POSTERITY]  

Older anvi'o conda environment was `anvi'o-8.0`  [deleted; ARM/osx-64 issues]
Date: 071625  
`anvi-self-test --suite mini` worked OK  
`anvi-self-test --suite pangenomics` worked OK  

### RESOURCES_RUN  
[anvi-setup-scg-taxonomy](https://anvio.org/help/main/programs/anvi-setup-scg-taxonomy)  
[anvi-setup-ncbi-cogs](https://anvio.org/help/main/programs/anvi-setup-ncbi-cogs)  
[anvi-setup-kegg-data](https://anvio.org/help/main/programs/anvi-setup-kegg-data), which interacts with [anvi-estimate-metabolism](https://anvio.org/help/main/programs/anvi-estimate-metabolism) and [anvi-reaction-network](https://anvio.org/help/main/programs/anvi-reaction-network)  
[anvi-setup-cazymes](https://anvio.org/help/main/programs/anvi-setup-cazymes)  
  
### DATABASE_SETUP
Workflow: [The anvi'o contigs workflow](https://anvio.org/help/main/workflows/contigs)  
Current database is stored at `/Users/Snacks/Grad_School/Moran_Lab/Projects/Orbaceae/Anvio`  
1. Ran `anvi-run-workflow -w contigs \
                  --get-default-config config-contigs-default.json`
2. Made .txt file containing name and path columns directing to each assembly stored in anvio_assemblies using custom script make_fasta_path_file.py  
3. Need to reformat the fasta files because they have funky stuff sometimes, so wrote custom bash script using `[anvi-script-reformat-fasta](https://anvio.org/help/main/programs/anvi-script-reformat-fasta/)`
4. Tried running `anvi-run-workflow -w contigs \
                  -c config-contigs.json \
                  --save-workflow-graph`  
---> ERROR: `AttributeError: module 'pulp' has no attribute 'list_solvers'. Did you mean: 'listSolvers'?` this is likely due to pulp having been updated; it was 2.8.0 in my current environment, so I ran `pip uninstall pulp` and then `pip install pulp==2.7.0` as suggested [here](https://github.com/zreitz/multismash/issues/15#issuecomment-1961828023); seems to have resolved the error!  
5. Ran `anvi-run-workflow -w contigs \
                  -c config-contigs.json`  
Run finished successfully.
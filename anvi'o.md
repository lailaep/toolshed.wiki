## Here is the correct way to initialize the correct bash/conda version:
1. Open Terminal; default should be zsh but we want bash
2. Run:
`exec bash`
3. Check:
`type conda` <- should return something starting with `conda is a function`  
4. Run:
`conda activate anvio-8.0`  
**Note:** If type conda does not say “conda is a function”, run:  
`source ~/miniconda3_rosetta/etc/profile.d/conda.sh`
5. Navigate to working directory:
`cd /Users/Snacks/Grad_School/Moran_Lab/Projects/Orbaceae/Anvio`

***
## 012826: Adding additional genomes

This may be a bad idea buuuut I am making a new working dir. containing some additional non-Orbaceae insect-associated genomes. Re ran the contigs workflow with all relevant reformatting steps. This new directory's path:  
`cd /Users/Snacks/Grad_School/Moran_Lab/Projects/Orbaceae/Anvio_insect_endosym`  

Hopefully I can merge the databases somehow down the line? Will see how this goes... if things look interesting I will probably *set up the working directory again with ALL of the genomes intended for inclusion from the top*.  


## 012326: Pangenomics attempt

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


## 091225: Current anvi'o conda environment is `anvi'o-8.0` run via ROSETTA
### Path to conda environment:
`/Users/Snacks/miniconda3_rosetta/envs/anvio-8.0`

### Resources I have set up:  
* [anvi-setup-scg-taxonomy](https://anvio.org/help/main/programs/anvi-setup-scg-taxonomy)  
* [anvi-setup-ncbi-cogs](https://anvio.org/help/main/programs/anvi-setup-ncbi-cogs)  
* [anvi-setup-kegg-data](https://anvio.org/help/main/programs/anvi-setup-kegg-data), which interacts with [anvi-estimate-metabolism](https://anvio.org/help/main/programs/anvi-estimate-metabolism) and [anvi-reaction-network](https://anvio.org/help/main/programs/anvi-reaction-network)  **Took about an hour to finish**
* [anvi-setup-cazymes](https://anvio.org/help/main/programs/anvi-setup-cazymes) 
* [anvi-setup-pfams](https://anvio.org/help/main/programs/anvi-setup-pfams)
* [anvi-setup-pdb-database](https://anvio.org/help/main/programs/anvi-setup-pdb-database) *THIS TAKES LIKE 15 HOURS*
* anvi-setup-interacdome  
* anvi-setup-modelseed-database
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
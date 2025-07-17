## 071625: Current anvi'o conda environment is `anvi'o-8.0`  

`anvi-self-test --suite mini` worked OK  
`anvi-self-test --suite pangenomics` worked OK  

### Resources I have set up:  
[anvi-setup-scg-taxonomy](https://anvio.org/help/main/programs/anvi-setup-scg-taxonomy)  
[anvi-setup-ncbi-cogs](https://anvio.org/help/main/programs/anvi-setup-ncbi-cogs)  
[anvi-setup-kegg-data](https://anvio.org/help/main/programs/anvi-setup-kegg-data), which interacts with [anvi-estimate-metabolism](https://anvio.org/help/main/programs/anvi-estimate-metabolism) and [anvi-reaction-network](https://anvio.org/help/main/programs/anvi-reaction-network)  
[anvi-setup-cazymes](https://anvio.org/help/main/programs/anvi-setup-cazymes)  
  
### I want to set up a new database.  
Workflow: [The anvi'o contigs workflow](https://anvio.org/help/main/workflows/contigs)  
Current database is stored at `/Users/Snacks/Grad_School/Moran_Lab/Projects/Orbaceae/whole_genome_sequencing/Anvio/anvio_assemblies`  
1. Ran `anvi-run-workflow -w contigs \
                  --get-default-config config-contigs-default.json`
2. Made .txt file containing name and path columns directing to each assembly stored in anvio_assemblies  
3. Tried running `anvi-run-workflow -w contigs \
                  -c config-contigs.json \
                  --save-workflow-graph`  
---> ERROR: `AttributeError: module 'pulp' has no attribute 'list_solvers'. Did you mean: 'listSolvers'?` this is likely due to pulp having been updated; it was 2.8.0 in my current environment, so I ran `pip uninstall pulp` and then `pip install pulp==2.7.0` as suggested [here](https://github.com/zreitz/multismash/issues/15#issuecomment-1961828023); seems to have resolved the error!  
4. Ran `anvi-run-workflow -w contigs \
                  -c config-contigs.json`  
Run finished successfully.
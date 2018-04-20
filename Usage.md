# Usage

### Pssst... 
The first steps in order to use this software are installing all it's [[Dependencies]] and generating the [[References]] it will use when running.

Once those previous steps are taken, you can start analyzing your samples. Take a look at the [[Directory Structure]] in order to understand how the analysis output is organized. All the directories of the analysis are created automatically.

## All set? 
Great! So you have made sure you have everything you need to make this run. Let's run it!. The gist of the analysis is as follows:

1. [[Quality control]]: trims your reads and makes them neat and beautiful for the next steps of the analysis.
2. [[Strain identification]]: this step allows us to identify the strains and find out which is the nearest reference available for the analysis.
3. [[Strain characterization]]: using a mapping approach resistance, virulence factor and ST are defined.
4. [[Mapping]]: mapping against reference selected in the previous step.
5. [[Variant Calling]]: calling of variants with two possible variant callers GATK and VarScan
6. [[Filtering step]]: low quality snps filtering
7. [[SNP-matrix]]: vcf conversion to snp-matrix in fasta format.
8. [[ML Phylogeny]]: maximum likelihood phylogeny.

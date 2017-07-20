## Input

Here we describe the files required for  the QTL  mapping
Each file contains compulsory fields with compulsory field naming and optional fields (specified by [])

### Feature annotation file 
A tab separated text file

Column names:

     feature_id
     chromosome
     start
     end
     ensembl_gene_id*
     strand*
     [gene_name]
     [superior_feature_id]

*optional for plotting

[] not currently used but taken along.

         s 
      `gfddgdfdgdf`
        asasasa

### Phenotype file
A tab separated text file  
 

     The first column contains `feature_id`
     The first line contains `sample_id`
 
Example to be provided


### Genotype file:
*  Plink files
 
####  link file 
Containing `sample_id` from the Genotype file and   `sample_id` from the Phenotype file:

### Covariate matrix file

A tab separated text file
  

     The first column contains `sample_id`
     The first line contains `covariates`


### Kinship matrix file

A tab separated text file  


     The first column contains `sample_id`
     The first line contains `sample_id`

### Sample mapping file
A tab separated text file

Column names:
     genotype_individual_id
     phenotype_sample_id

### Output folder location

## Input

Here we describe the files required for  the QTL  mapping
Each file contains compulsory fields with compulsory field naming and optional fields (specified by [])

### Annotation features 
A tab separated text file

Column names:

     feature_id
     chromosome
     feature_start
     feature_end
     [ensembl_gene_id]
     [feature_strand]
     [gene_name]
     [superior_feature_id]


### Phenotype file
A tab separated text file  
 

     The first column contains `feature_id`
     The first line contains `sample_id`
 
Example to be provided


### Genotypes:
*  Plink files
 
####  link file 
Containing `sample_id` from the Genotype file and   `sample_id` from the Phenotype file:

3)  Covariate matrix

A tab separated text file
  

     The first column contains `sample_id`
     The first line contains `covariates`


5) Kinship matrix

A tab separated text file  


     The first column contains `sample_id`
     The first line contains `sample_id`


6)  Output folder location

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
   
text file / matrix/ tab
 row  names are feature_id
    column name = sample name
    line name = feature_id/
examle


2) Genotypes:
*  Plink files

         description of the plink input?
2) 2. 0 link file Genotypes:

3)  Covariate matrix
    tab txt 
    sampels rows 
    covariate columns

5) Kinship matrix
    column name = sample_id
    row name = sample_id
    line name = sample_id

6)  Output folder location
